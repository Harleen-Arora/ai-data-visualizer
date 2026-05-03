# AI Data Visualizer

An interactive Jupyter Notebook project that leverages AI to generate and visualize data about AI models' performance metrics, specifically speed scores.

## Description

This project demonstrates the integration of AI APIs (Groq) with data visualization tools (Plotly) to create dynamic, AI-generated dashboards. The notebook generates speed benchmark data for popular AI models using the Groq API and presents it in an engaging bar chart visualization.

## Features

- **AI-Powered Data Generation**: Uses Groq's Llama model to generate realistic speed scores for AI models
- **Interactive Visualization**: Creates beautiful, dark-themed bar charts using Plotly
- **API Integration**: Seamlessly connects to external AI services
- **Jupyter Notebook Interface**: Easy-to-follow, executable code cells

## Project Structure

```
ai-data-visualizer/
├── ai-data-visualizer.ipynb    # Main Jupyter Notebook with all code and visualizations
├── requirements.txt             # Python dependencies
├── README.md                    # This file
├── .env                         # Environment variables with API key (contains GROQ_API_KEY)
├── .gitignore                   # Git configuration to exclude .env and .venv
└── .venv/                       # Python virtual environment directory
```

### File Descriptions

- **ai-data-visualizer.ipynb**: The main interactive notebook containing:
  - Cell 1: Import required libraries
  - Cell 2: Load API key from environment variables
  - Cell 3: Generate AI model data using Groq API
  - Cell 4: Create interactive bar chart visualization

- **requirements.txt**: Lists all Python package dependencies needed to run the notebook

- **.env**: Configuration file containing your Groq API key (created during setup, never commit to version control)

- **.gitignore**: Git configuration file to prevent accidental commits of `.env` and `.venv` directories

- **.venv/**: Python virtual environment directory (automatically created, contains installed packages)

## Prerequisites

- Python 3.7+
- A Groq API key (already set up in `.env`)

## Getting Started

The virtual environment and all project files have been configured. To work with this project:

1. **Activate the Virtual Environment:**
   - **Windows PowerShell**: `.venv\Scripts\Activate.ps1`
   - **Windows Command Prompt**: `.venv\Scripts\activate.bat`
   - **macOS/Linux**: `source .venv/bin/activate`

2. **Verify Dependencies:**
   All required packages are listed in `requirements.txt` and installed in your `.venv`

3. **Check Your API Key:**
   Your Groq API key is stored in the `.env` file (protected by `.gitignore`)

## Project Setup Details

### Virtual Environment (.venv)
- **Status**: ✅ Already created and configured
- **Location**: `.venv/` directory
- **Contains**: All installed Python packages and dependencies
- **Git Status**: Excluded via `.gitignore` (not pushed to repository)

### Environment Variables (.env)
- **Status**: ✅ Created with your Groq API key
- **Content**: `GROQ_API_KEY=your_generated_key`
- **Security**: Protected by `.gitignore` (never committed to version control)
- **Update**: Edit the `.env` file directly if you need to change your API key

### Git Ignore (.gitignore)
- **Status**: ✅ Configured to protect sensitive files
- **Excludes**:
  - `.env` - Your API key stays private
  - `.venv` - Virtual environment is local only (too large to commit)

## Usage

1. Open the `ai-data-visualizer.ipynb` notebook in Jupyter Lab or Jupyter Notebook
2. Run the cells in order:
   - Import libraries
   - Set up API key
   - Generate AI model data
   - Visualize the results

The notebook will generate speed scores for 5 famous AI models and display them in an interactive bar chart.

## Customization

You can generate any kind of visualization by changing the prompt in the "GENERATE AI MODEL SPEED DATA" code cell. Modify the system and user messages to request different types of data (e.g., accuracy scores, energy consumption, market share) or different categories of items to visualize. The AI will generate the corresponding data, and you can adjust the Plotly code in the visualization cell to create different chart types (bar, line, pie, etc.).

## Dependencies

The project uses the following main libraries:
- `groq`: For AI API interactions
- `plotly`: For data visualization
- `python-dotenv`: For environment variable management

See `requirements.txt` for the complete list of dependencies.

## Troubleshooting

- **API Key Issues**: Ensure your `.env` file is correctly configured and the API key is valid
- **Import Errors**: Make sure all dependencies are installed via `pip install -r requirements.txt`
- **Visualization Not Showing**: Ensure you're running the notebook in an environment that supports Plotly (Jupyter Lab recommended)
.