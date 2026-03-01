# 🌤️ Agentic AI Building Blocks using Amazon Bedrock

A hands-on project demonstrating how to build **Agentic AI** applications using **Amazon Bedrock** and **Claude 4.5 Sonnet**. The Weather AI Agent autonomously reasons about user queries, plans API calls, executes them, and synthesizes results — showcasing core agentic patterns in a real-world use case.

![Weather AI Agent Demo](public/demo.png)

---

## 🏗️ Architecture

The agent follows a multi-step agentic workflow where each phase is orchestrated by AI:

![Architecture Diagram](public/arch.png)

| Step | Phase | Description |
|------|-------|-------------|
| 1 | **User Input** | User provides a location (city name, ZIP code, or natural language description) |
| 2 | **AI Planning** | Claude 4.5 Sonnet analyzes the location and generates the appropriate NWS API URL |
| 3 | **Points API Call** | Agent executes a `curl` request to the NWS Points API to retrieve the forecast office |
| 4 | **URL Extraction** | Agent parses the JSON response and extracts the forecast endpoint |
| 5 | **Forecast API Call** | Agent fetches the full weather forecast data from the NWS |
| 6 | **AI Processing** | Claude converts raw JSON forecast data into a human-readable weather summary |

---

## 📁 Project Structure

```
├── weather_agent_cli.py   # Command-line interface for the weather agent
├── weather_agent_web.py   # Streamlit web interface with step-by-step visualization
├── requirements.txt       # Python dependencies
├── .env                   # AWS credentials and configuration (not committed)
└── public/
    ├── arch.png           # Architecture diagram
    └── demo.png           # Application demo screenshot
```

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.9+**
- **AWS Account** with Amazon Bedrock access enabled
- **AWS CLI** configured with valid credentials (`aws configure`)
- Access to **Claude 4.5 Sonnet** model in the `us-west-2` region

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd "Agentic AI Building Blocks using Amazon Bedrock"
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\Activate.ps1
   # macOS/Linux
   source .venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**

   Create a `.env` file in the project root with your AWS credentials:
   ```env
   AWS_ACCESS_KEY_ID=your_access_key
   AWS_SECRET_ACCESS_KEY=your_secret_key
   AWS_DEFAULT_REGION=us-west-2
   ```

---

## 🖥️ Usage

### CLI Mode

Run the agent in your terminal for a quick interactive session:

```bash
python weather_agent_cli.py
```

You will be prompted to enter a location. The agent walks through each step, printing progress and the final weather summary.

**Example:**
```
🌤️ Welcome to the Weather AI Agent!
🔍 Enter a location name or description: Seattle

🚀 Starting weather analysis for 'Seattle'...
Step 1: 🧠 AI Planning Phase
✅ Generated Points API URL: https://api.weather.gov/points/47.6062,-122.3321
Step 2: 🔗 Points API Execution
✅ Received points data
...
Step 6: 💬 Weather Forecast
==============================
☀️ Seattle Weather Summary ...
```

### Web Mode (Streamlit)

Launch the interactive web dashboard with real-time step-by-step visualization:

```bash
streamlit run weather_agent_web.py
```

The web interface provides:
- Visual step-by-step agent workflow
- Expandable raw API responses for debugging
- Real-time process status panel
- Suggested example queries

---

## 🔧 How This Project Uses AWS Services

### Amazon Bedrock
- Provides access to **Claude 4.5 Sonnet** foundation model
- Handles AI reasoning (location analysis, API planning, data summarization)
- Uses the `bedrock-runtime` service via the **Converse API**

### AWS IAM
- Manages credentials and permissions for Bedrock access
- Configure via AWS CLI or environment variables

### Boto3
- The `boto3` Python SDK connects the application to Bedrock programmatically

---

## 🤖 What Makes This "Agentic"?

| Principle | Implementation |
|-----------|---------------|
| **Reasoning** | AI understands diverse location formats (cities, ZIP codes, descriptions) |
| **Planning** | Generates appropriate API call sequences autonomously |
| **Action** | Executes real-world HTTP requests to external APIs |
| **Processing** | Converts complex JSON data into actionable insights |
| **Adaptation** | Handles different location types without hardcoded rules |

---

## 💡 Example Queries

Try these locations to explore the agent's capabilities:

| Query | Tests |
|-------|-------|
| `Seattle` | City name recognition |
| `90210` | ZIP code handling |
| `New York City` | Multi-word city parsing |
| `Miami, FL` | State abbreviation support |
| `National park near Homestead in Florida` | Natural language reasoning |
| `Largest City in California` | Knowledge-based location finding |

---

## 📦 Requirements

| Package | Purpose |
|---------|---------|
| `boto3` | AWS SDK for Bedrock access |
| `flask` | Web framework (optional) |
| `python-dotenv` | Environment variable management |
| `requests` | HTTP requests |
| `streamlit` | Web UI for the agent |
| `Pillow` | Image handling in Streamlit |

---

## ⚠️ Disclaimer

This application uses official **National Weather Service (NWS)** data for educational and demonstration purposes. For critical weather decisions, always consult official sources.

---

## 📄 License

MIT License
