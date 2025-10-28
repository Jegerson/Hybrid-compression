# Hybrid Text Compression System

## Overview

This is a web-based hybrid text compression system that combines Huffman coding and LZW (Lempel-Ziv-Welch) algorithms to achieve superior compression ratios for text files. The application provides a user-friendly interface for uploading, compressing, and managing text files with user authentication and session management.

The system is built as a Flask web application with SQLite database storage, supporting file uploads up to 16MB and providing compression analytics to users through an intuitive dashboard interface.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Template Engine**: Jinja2 templates with a base template system for consistent UI
- **Styling**: Custom CSS with CSS variables for theming, responsive design principles
- **JavaScript**: Vanilla JavaScript for client-side interactions including file upload handling, toast notifications, and form validation
- **UI Components**: Modern interface with drag-and-drop file upload, progress indicators, and compression results visualization

### Backend Architecture
- **Web Framework**: Flask with SQLAlchemy ORM for database operations
- **Database**: SQLite for development and testing, with models for User and TextFile entities
- **Authentication**: Session-based authentication using Werkzeug's password hashing
- **File Handling**: Secure file upload with size limitations and filename sanitization
- **Compression Engine**: Custom implementation of Huffman coding and LZW algorithms stored in Python modules

### Data Storage
- **Primary Database**: SQLite database (`compression_db.sqlite`) with two main tables:
  - Users table: stores user credentials, registration dates, and relationships
  - TextFiles table: tracks uploaded files, metadata, and user associations
- **File Storage**: Local filesystem storage with separate directories for uploads and compressed files
- **Session Storage**: Flask session management for user authentication state

### Security Features
- **Password Security**: Werkzeug password hashing for secure credential storage
- **File Security**: Secure filename handling and file type validation
- **Session Security**: Configurable session cookie settings with HTTPOnly and SameSite protection
- **Upload Limits**: 16MB file size limit and .txt file type restriction

### Configuration Management
- **Environment-based Config**: Separate configuration classes for development, production, and testing
- **Secret Management**: Environment variable support for sensitive configuration
- **Database Configuration**: Flexible database URI configuration with SQLite default

## External Dependencies

### Core Framework Dependencies
- **Flask 2.3.3**: Web application framework for routing, templating, and request handling
- **Flask-SQLAlchemy 3.0.5**: ORM integration for database operations and model definitions
- **Werkzeug 2.3.7**: WSGI utilities for security functions and file handling

### Deployment and Environment
- **Gunicorn 21.2.0**: WSGI HTTP server for production deployment
- **python-dotenv 1.0.0**: Environment variable management for configuration

### Frontend Assets
- **Google Fonts**: Inter font family for modern typography
- **Font Awesome 6.0.0**: Icon library for user interface elements

### Database
- **SQLite**: Embedded database engine (no external database server required)
- **Future PostgreSQL Support**: Architecture supports easy migration to PostgreSQL through SQLAlchemy

The system is designed with modularity in mind, allowing for easy scaling and migration to more robust database solutions when needed. The compression algorithms are implemented as separate modules that can be extended or replaced without affecting the core web application structure.