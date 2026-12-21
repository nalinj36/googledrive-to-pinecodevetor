# Googledrive-to-pinecodevetor


## About the Project

This project is a document processing workflow built using n8n. It takes a document from Google Drive, processes the content and stores it in Pinecone Vector Store.

The main purpose of this workflow is to prepare documents for AI-based search and retrieval. Instead of keeping the entire document as one large piece of text, the content is divided into smaller chunks and converted into vector embeddings.

## How It Works

The workflow follows these steps:

1. **Manual Trigger:** Starts the workflow when the Execute Workflow button is clicked.
2. **Google Drive – Download File:** Downloads the selected document from Google Drive.
3. **Google Embeddings:** Converts text into numerical vector representations.
4. **Recursive Character Text Splitter:** Divides the document into smaller text chunks.
5. **Default Data Loader:** Loads and prepares the document content using the configured text splitter.
6. **Pinecone Vector Store:** Stores the processed document and its embeddings in the vector database.

## Tools and Technologies Used

- n8n – Workflow automation
- Google Drive – Document storage and file download
- Google Embeddings – Text embedding generation
- Recursive Character Text Splitter – Document chunking
- Pinecone – Vector database

## Purpose

The purpose of this workflow is to make document content easier to search and retrieve based on its meaning rather than just matching exact words.

The stored document vectors can be used in future AI applications, such as document-based chatbots, knowledge assistants and Retrieval-Augmented Generation (RAG) systems.

## Workflow Execution

The workflow currently uses a manual trigger. After configuring the required Google Drive, embedding and Pinecone credentials, the workflow can be executed using the Execute Workflow button.

## Future Improvements

- Add automatic file detection when new documents are uploaded to Google Drive.
- Connect the vector database to an AI chatbot.
- Allow users to ask questions based on uploaded documents.
- Improve document retrieval and search functionality.


