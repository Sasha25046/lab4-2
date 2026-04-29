rm -rf build
mkdir build
cd build
cmake ..
make
./run_tests

pip install lizard

cd ..
lizard Lexer.h

sudo apt-get update
sudo apt-get install cppcheck


cppcheck --enable=all --inconclusive --std=c++17 --language=c++ \
--suppress=missingIncludeSystem \
--suppress=unusedFunction \
Lexer.h tests.cpp test_config.h

Минулий код
#ifndef LEXER_H
#define LEXER_H

#include <iostream>
#include <string>
#include <unordered_map>
#include <vector>
#include <cctype>
#include <stdexcept>

enum class TokenType {
    KEYWORD, IDENTIFIER, INTEGER_LITERAL, FLOAT_LITERAL,
    STRING_LITERAL, PUNCTUATOR, UNKNOWN
};

struct Token {
    TokenType type;
    std::string value;
    Token(TokenType t, std::string v) : type(t), value(v) {} 
};

class LexicalAnalyzer {
private:
    std::string input;
    size_t position;
    std::unordered_map<std::string, TokenType> keywords;

    void initKeywords() {
        std::vector<std::string> words = {"var", "let", "const", "function", "return", "if", "else", "for", "while", "class", "new"};
        for (auto w : words) {
            keywords[w] = TokenType::KEYWORD;
        }
    }

    bool isDigit(char c) { return isdigit(c); }

public:
    LexicalAnalyzer(std::string source) : input(source), position(0) {
        initKeywords();
    }

    std::vector<Token> tokenize() {
        std::vector<Token> tokens;
        while (position < input.size()) {
            char c = input[position];

            if (isspace(c)) {
                position++;
                continue;
            }

            if (isalpha(c) || c == '_' || c == '$') {
                size_t start = position;
                while (position < input.size() && (isalnum(input[position]) || input[position] == '_' || input[position] == '$')) {
                    position++;
                }
                std::string word = input.substr(start, position - start);
                if (keywords.count(word)) tokens.emplace_back(TokenType::KEYWORD, word);
                else tokens.emplace_back(TokenType::IDENTIFIER, word);
                continue;
            }

            if (isdigit(c)) {
                size_t start = position;
                bool hasDot = false;
                while (position < input.size() && (isdigit(input[position]) || input[position] == '.')) {
                    if (input[position] == '.') {
                        if (hasDot) break;
                        hasDot = true;
                    }
                    position++;
                }
                tokens.emplace_back(hasDot ? TokenType::FLOAT_LITERAL : TokenType::INTEGER_LITERAL, input.substr(start, position - start));
                continue;
            }

            if (c == '"' || c == '\'') {
                char quote = c;
                size_t start = position;
                position++;
                while (position < input.size() && input[position] != quote) {
                    position++;
                }
                
                if (position >= input.size()) {
                    throw std::runtime_error("Unterminated string literal");
                }
                
                position++;
                tokens.emplace_back(TokenType::STRING_LITERAL, input.substr(start, position - start));
                continue;
            }

            std::string punct = "();,.{}[]=";
            if (punct.find(c) != std::string::npos) {
                tokens.emplace_back(TokenType::PUNCTUATOR, std::string(1, c));
                position++;
                continue;
            }

            tokens.emplace_back(TokenType::UNKNOWN, std::string(1, c));
            position++;
        }
        return tokens;
    }
};

#endif

Новий код
#ifndef LEXER_H
#define LEXER_H

#include <string>
#include <unordered_map>
#include <vector>
#include <cctype>
#include <stdexcept>

enum class TokenType {
    KEYWORD,
    IDENTIFIER,
    INTEGER_LITERAL,
    FLOAT_LITERAL,
    STRING_LITERAL,
    PUNCTUATOR,
    UNKNOWN
};

struct Token {
    TokenType type;
    std::string value;

    Token(TokenType t, const std::string& v)
        : type(t), value(v) {}
};

class LexicalAnalyzer {
private:
    std::string input;
    size_t position;
    std::unordered_map<std::string, TokenType> keywords;

    void initKeywords() {
        const std::string words[] = {
            "var","let","const","function","return","if","else",
            "for","while","class","new","this","true","false",
            "null","undefined","import","export"
        };

        for (const auto& w : words) {
            keywords[w] = TokenType::KEYWORD;
        }
    }

    static bool isAlpha(char c) {
        return std::isalpha(static_cast<unsigned char>(c)) || c == '_' || c == '$';
    }

    void handleString(std::vector<Token>& tokens) {
        char quote = input[position];
        size_t start = position++;

        while (position < input.size() && input[position] != quote) {
            position++;
        }

        if (position >= input.size()) {
            throw std::runtime_error("Unterminated string literal");
        }

        position++;

        tokens.emplace_back(
            TokenType::STRING_LITERAL,
            input.substr(start, position - start)
        );
    }

    void handleNumber(std::vector<Token>& tokens) {
        size_t start = position;
        bool hasDot = false;

        while (position < input.size()) {
            char current = input[position];

            if (std::isdigit(static_cast<unsigned char>(current))) {
                position++;
            }
            else if (current == '.' && !hasDot) {
                if (position + 1 < input.size() &&
                    std::isdigit(static_cast<unsigned char>(input[position + 1]))) {
                    hasDot = true;
                    position++;
                } else {
                    break;
                }
            }
            else {
                break;
            }
        }

        std::string value = input.substr(start, position - start);

        tokens.emplace_back(
            hasDot ? TokenType::FLOAT_LITERAL : TokenType::INTEGER_LITERAL,
            value
        );
    }

    void handleIdentifier(std::vector<Token>& tokens) {
        size_t start = position;

        while (position < input.size() &&
               (std::isalnum(static_cast<unsigned char>(input[position])) ||
                input[position] == '_' ||
                input[position] == '$')) {
            position++;
        }

        std::string word = input.substr(start, position - start);

        tokens.emplace_back(
            keywords.count(word) ? TokenType::KEYWORD : TokenType::IDENTIFIER,
            word
        );
    }

public:
    explicit LexicalAnalyzer(const std::string& source)
        : input(source), position(0) {
        initKeywords();
    }

    std::vector<Token> tokenize() {
        std::vector<Token> tokens;

        const std::string punct = "();,.{}[]=";

        while (position < input.size()) {
            char c = input[position];

            if (std::isspace(static_cast<unsigned char>(c))) {
                position++;
                continue;
            }

            if (c == '"' || c == '\'' || c == '`') {
                handleString(tokens);
                continue;
            }

            if (std::isdigit(static_cast<unsigned char>(c))) {
                handleNumber(tokens);
                continue;
            }

            if (isAlpha(c)) {
                handleIdentifier(tokens);
                continue;
            }

            if (punct.find(c) != std::string::npos) {
                tokens.emplace_back(TokenType::PUNCTUATOR, std::string(1, c));
                position++;
                continue;
            }

            tokens.emplace_back(TokenType::UNKNOWN, std::string(1, c));
            position++;
        }

        return tokens;
    }
};

#endif