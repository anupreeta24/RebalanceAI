# RebalanceAI — Smart Stock & Portfolio Analysis

An AI-powered financial analysis platform that combines technical indicators, market sentiment, and portfolio optimization through an intuitive Streamlit interface.

## 🚀 Overview

RebalanceAI is a comprehensive stock analysis system built with LangChain 1.0.0 that provides:
- **Real-time stock analysis** with technical indicators and sentiment scoring
- **Multi-stock comparisons** with visual dashboards
- **Portfolio recommendations** based on risk profiles
- **Interactive web interface** powered by Streamlit
- **Automatic data persistence** with JSON file exports

**We have also conducted Multi-LLM Performance Evaluation and Comparision and can be seen in the below sections**

## 🏗️ Architecture

### Core Components

**`Stock Analysis Agent`** - The analytical engine
- `StockAnalysisAgent`: Main LangChain agent with tool orchestration
- `StockDataFetcher`: yfinance integration for price data and fundamentals
- `NewsSentimentAnalyzer`: Reddit PRAW integration for sentiment analysis
- `FusionScoring`: Combines technical and sentiment metrics
- **JSON Data Export**: Automatically saves raw yfinance and Reddit data

**`Stock Visualization`** - Visualization layer
- `StockAgentVisualizer`: Orchestrates analysis + visualization
- `StockVisualization`: Plotly-based chart generation
- **Plot Types**: Single stock, comparison, portfolio allocation charts

**`Streamlit UI`** - Streamlit web interface
- **4 Analysis Tabs**: Single Stock, Comparison, Portfolio, Custom Query
- **Real-time Processing**: Cached agent initialization for performance
- **Interactive Controls**: Model selection, visualization toggles
- **Session State Management**: Maintains tab state across interactions

## 🔧 Key Features

### 1. Multi-Modal Analysis
- **Technical Indicators**: Volatility, Sharpe ratio, moving averages, returns
- **Sentiment Analysis**: Reddit post analysis with LLM-powered scoring
- **Fundamental Data**: Market cap, P/E ratio, sector classification
- **Fusion Scoring**: Weighted combination of technical and sentiment metrics

### 2. Interactive Web Interface
- **Tab-based Navigation**: Organized analysis workflows
- **Real-time Visualizations**: Plotly charts with dark theme
- **Model Flexibility**: Support for GPT-4o, GPT-3.5-turbo, Claude Sonnet
- **Responsive Design**: Wide layout with custom CSS styling

### 3. Data Persistence
- **Automatic JSON Export**: Raw data saved for each analysis
- **Timestamped Files**: `yfinance_data_SYMBOL_TIMESTAMP.json`
- **Reddit Data Capture**: `reddit_data_SYMBOL_TIMESTAMP.json`
- **Comprehensive Metadata**: Company info, post scores, analysis timestamps

## 🛠️ Implementation Details

### LangChain 1.0.0 Integration
```python
# Agent creation with middleware
self.agent = create_agent(
    model=self.model,
    tools=self.tools,
    state_schema=StockAnalysisState,
    middleware=self.middleware,
    checkpointer=self.memory
)
```

### Data Flow Architecture
1. **Query Processing** → Intent detection and routing
2. **Data Fetching** → Parallel yfinance + Reddit API calls
3. **Analysis Pipeline** → Technical indicators + sentiment scoring
4. **Fusion Scoring** → Weighted combination (60% technical, 40% sentiment)
5. **Visualization** → Plotly chart generation based on query type
6. **Data Export** → JSON file creation with raw data

### Streamlit State Management
```python
# Tab persistence across button clicks
if 'active_tab' not in st.session_state:
    st.session_state.active_tab = 0

# Cached agent initialization
@st.cache_resource
def get_visual_agent(model_name: str):
    return StockAgentVisualizer(model_name=model_name, use_memory=False)
```

## 🚀 Quick Start

### 1. Environment Setup
```bash
export OPENAI_API_KEY="your-openai-key"
export GOOGLE_API_KEY="your-google-genai-key"
export NEWS_API_KEY="your-news-api-key"
# Optional Reddit credentials for enhanced sentiment
export REDDIT_CLIENT_ID="your-reddit-client-id"
export REDDIT_CLIENT_SECRET="your-reddit-secret"
```

### 2. Install Dependencies
```bash
pip install streamlit plotly yfinance pandas numpy requests praw python-dotenv
pip install langchain>=1.0.0 langgraph>=0.1.0
```

### 3. Run the Application
```bash
# Web interface
streamlit run app.py
```

## 📊 Usage Examples

### Single Stock Analysis
```python
controller = StockAgentVisualizer(model_name="gpt-4o")
result, fig = controller.analyze_and_plot(
    "Analyze AAPL comprehensively", 
    plot_type='single'
)
# Automatically saves: yfinance_data_AAPL_*.json, reddit_data_AAPL_*.json
```

### Stock Comparison
```python
result, fig = controller.analyze_and_plot(
    "Compare TSLA, NVDA based on volatility and sentiment",
    plot_type='comparison'
)
```

### Portfolio Recommendations
```python
result, fig = controller.analyze_and_plot(
    "Recommend a moderate risk portfolio",
    plot_type='portfolio'
)
```


## 🤖 Model Performance Comparison

Based on extensive testing across different AI models, here's how each performs with RebalanceAI:

### **GPT-4o** ⭐⭐⭐⭐⭐
- **Analytical Depth**: Exceptional financial reasoning with nuanced market insights
- **Response Quality**: Highly structured, professional-grade analysis with clear recommendations
- **Speed**: Moderate processing time (~3-5 seconds per analysis)
- **Best For**: Complex portfolio optimization, detailed technical analysis, professional reports
- **Strengths**: Superior understanding of market dynamics, excellent risk assessment

### **Claude Sonnet** ⭐⭐⭐⭐
- **Analytical Depth**: Strong reasoning with human-like explanations
- **Response Quality**: Well-articulated insights with balanced perspectives
- **Speed**: Fast processing (~2-3 seconds per analysis)
- **Best For**: Educational content, balanced risk analysis, clear explanations
- **Strengths**: Excellent at explaining complex financial concepts, reliable sentiment analysis

### **Gemini 2.5 Flash** ⭐⭐⭐
- **Analytical Depth**: Good basic analysis with room for improvement in complex scenarios
- **Response Quality**: Decent structure but occasionally less detailed
- **Speed**: Very fast processing (~1-2 seconds per analysis)
- **Best For**: Quick analysis, basic comparisons, cost-effective operations
- **Strengths**: Fastest response time, good for high-volume analysis

### **Recommendation**
- **Production Use**: GPT-4o for highest quality analysis
- **Development/Testing**: Claude Sonnet for balanced performance
- **High-Volume Operations**: Gemini 2.5 Flash for speed and cost efficiency

## 🎯 Key Benefits

- **Comprehensive Analysis**: Technical + sentiment + fundamental data
- **User-Friendly Interface**: Intuitive Streamlit web app
- **Data Transparency**: Automatic JSON exports for audit trails
- **Scalable Architecture**: Modular design with LangChain 1.0.0
- **Real-time Processing**: Cached agents for optimal performance
- **Visual Insights**: Interactive Plotly charts for data exploration
