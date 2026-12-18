# AI Chatbot: Local AI Chat with Spring Boot and Ollama

A chat application that runs on your own machine. It uses Spring Boot and
Spring AI to talk to a local Ollama model (CodeLlama), so no cloud API key
is needed and your questions stay private.

## Features
- Chat web page with code blocks and a copy button
- REST endpoint: `GET /chat?q=your question`
- Local LLM through Ollama (CodeLlama by default)

## Tech Stack
Java 21, Spring Boot 4.2, Spring AI, Ollama, MySQL, HTML/CSS/JavaScript

## Getting Started
1. Install [Ollama](https://ollama.com) and run `ollama pull codellama`
2. Create a MySQL database and update the datasource settings in
   `src/main/resources/application.properties`
3. Run `SimpletwoApplication`
4. Open http://localhost:8080/ in your browser

## Configuration
```properties
spring.ai.ollama.chat.options.model=codellama
spring.datasource.url=jdbc:mysql://localhost:3306/simpletwo?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
```
