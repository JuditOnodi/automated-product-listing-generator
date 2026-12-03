# Automated Product Listing Generator

**Ironhack Lab | Generative AI & API Integration**

An AI-powered product listing generator that uses the OpenAI API and GPT-4o vision capabilities to automatically create e-commerce product listings from product images and metadata.

## Project Overview

Creating high-quality product descriptions manually can be time-consuming and inconsistent. This project demonstrates how generative AI can automate the process by analyzing product images and available product information to produce structured, SEO-friendly listings.

The Python application processes product images, combines visual information with product metadata, sends the input to the OpenAI API, and saves the generated listings as JSON files.

## Objectives

- Integrate the OpenAI API using secure API authentication.
- Use GPT-4o vision capabilities to analyze product images.
- Encode images into Base64 format for API transmission.
- Create structured prompts using product metadata.
- Generate SEO-friendly product titles, descriptions, features and keywords.
- Process multiple products and handle errors.
- Save generated listings in JSON format.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| OpenAI API | AI-powered content generation |
| GPT-4o | Product image analysis and listing generation |
| Hugging Face Datasets | Fashion product dataset |
| Pandas | Product data handling |
| Pillow (PIL) | Image processing |
| Base64 | Image encoding |
| JSON | Structured output storage |
| python-dotenv | Secure API credential loading |
| VS Code | Development environment |

## Workflow

1. **API Authentication** – Load the OpenAI API credential securely from a local environment file.
2. **Dataset Preparation** – Load 100 product records from the Hugging Face fashion product dataset.
3. **Image Processing** – Save product images
