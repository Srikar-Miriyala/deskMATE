# DeskMate

DeskMate is a local desktop AI agent for multitasking, file management, and system automation. It pairs a React and Electron interface with a Python backend powered by FastAPI and the Google Gemini API.

## Features

- **Conversational AI**: Natural-language chat interface for everyday tasks and queries.
- **File Management**: Read, summarize, search, and create files and folders directly from chat.
- **Email Drafting**: Generate structured, ready-to-send email drafts on demand.
- **System Control**: Launch applications, open websites, and invoke the terminal.
- **Media Control**: Search and play YouTube content from natural-language prompts.
- **Local-First Execution**: Runs locally with built-in safety checks before executing system commands.
- **Modern UI**: Glassmorphism dark-mode interface built with React and Electron.

## Getting Started

### Prerequisites

- Python 3.8+
- Node.js and npm
- Google Gemini API Key

### Installation

1. **Clone the repository**

   ```bash
   git clone [https://github.com/Srikar-Miriyala/deskMATE.git](https://github.com/Srikar-Miriyala/deskMATE.git)
   cd deskMATE
   ```

2. **Backend Setup**

   ```bash
   pip install -r requirements.txt
   ```

   Create a `.env` file in the root directory:

   ```env
   GEMINI_API_KEY=your_api_key_here
   ```

3. **Frontend Setup**

   ```bash
   cd frontend-desktop
   npm install
   ```

### Running the Application

1. **Start the Backend**

   ```bash
   python run.py
   ```

2. **Start the Frontend** (in a new terminal)

   ```bash
   cd frontend-desktop
   npm run electron:dev
   ```

## Usage Examples

- `"Open YouTube and play RRR glimpse"`
- `"Create folder ProjectX"`
- `"Summarize report.pdf"`
- `"Open terminal"`
- `"Draft an email to my manager about the schedule delay"`

## Tech Stack

- **Backend**: Python, FastAPI, Google Gemini API
- **Frontend**: React, Electron, Tailwind CSS


   

