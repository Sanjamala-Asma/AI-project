# Intelligent RAG-Based Chatbot using LangChain & LLMs

The Intelligent RAG-Based Chatbot is a Data Science and Artificial Intelligence learning assistant developed using Retrieval-Augmented Generation (RAG) technology. The main goal of this project is to help students and beginners understand technical concepts by providing relevant, context-based answers from a customized knowledge base.

## Problem Statement

Students often face difficulties finding clear and relevant information about Data Science and AI topics from different learning resources. This project aims to solve this problem by developing an interactive chatbot that retrieves information from a predefined knowledge base and generates meaningful responses using a Large Language Model (LLM).

## Project Objectives

- Develop an intelligent chatbot for Data Science and AI learning.
- Create a customized knowledge base containing technical study materials.
- Retrieve relevant information based on user queries.
- Generate context-aware responses using an LLM.
- Provide a simple and interactive user interface.

## Technologies Used

- **Python:** Main programming language.
- **LangChain:** Document processing and text splitting.
- **Sentence Transformers:** Generates text embeddings using the all-MiniLM-L6-v2 model.
- **ChromaDB:** Stores vector embeddings and supports similarity-based retrieval.
- **Ollama:** Runs the Phi-3 Mini language model locally.
- **Gradio:** Creates an interactive chatbot interface.
- **Google Colab:** Development and execution environment.

## Project Workflow

First, a customized knowledge base is created with information about Python, SQL, Statistics, Machine Learning, Deep Learning, and Data Science. The documents are divided into smaller chunks using RecursiveCharacterTextSplitter.

Next, Sentence Transformers converts the text chunks into numerical embeddings. These embeddings are stored in ChromaDB. When a user asks a question, the system searches for relevant information using similarity-based retrieval.

The retrieved information is added to the prompt and passed to the Ollama Phi-3 Mini model to generate a context-based response. Finally, Gradio provides an interactive interface for users to communicate with the chatbot.

## Key Features

- Domain-specific question answering.
- Context-based response generation.
- Vector similarity search.
- Custom knowledge base integration.
- Interactive Gradio interface.
- Sample question testing and unknown-question handling.

## Learning Outcomes

This project provided practical experience in Python, NLP, embeddings, vector databases, RAG architecture, LLM integration, and chatbot development.

## Conclusion

The project demonstrates the practical application of Retrieval-Augmented Generation in building an intelligent learning assistant that combines information retrieval with Large Language Models.
