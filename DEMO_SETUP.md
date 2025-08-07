# J.A.R.V.I.S. Demo Setup Guide

## 🚀 Quick Start (Demo Mode)

The application is now running in **Demo Mode**, which means you can explore all features without needing API keys!

### What's Working Right Now:

✅ **Web Interface**: Access at `http://localhost:5000`  
✅ **Workspace Management**: Create, import, and manage workspaces  
✅ **Terminal Integration**: Full terminal functionality with xterm.js  
✅ **File Management**: Browse, create, edit, and organize files  
✅ **Demo AI Responses**: Simulated responses from all 12 AI models  
✅ **Code Generation Demo**: See how AI would generate code for you  
✅ **Chat Demo**: Experience AI-powered code discussions  

### 🤖 Demo Mode Features:

- **12 AI Models Available**: DeepSeek R1, DeepSeek V3, Codestral, Gemini 2.0, Grok 2, Claude 3.5 Sonnet, GPT-4 variants, and o1 models
- **Simulated Responses**: Realistic demo responses showing what each model would provide
- **Code Generation**: Creates example files demonstrating AI capabilities  
- **No API Keys Required**: Perfect for testing and evaluation

### 🔧 How to Enable Full AI Functionality:

1. **Get API Keys** from your preferred providers:
   - [DeepSeek](https://platform.deepseek.com/) - `DEEPSEEK_API_KEY`
   - [OpenRouter](https://openrouter.ai/) - `OPENROUTER_API_KEY` 
   - [OpenAI](https://platform.openai.com/) - `OPENAI_API_KEY`
   - [Anthropic](https://console.anthropic.com/) - `ANTHROPIC_API_KEY`
   - [Google AI](https://makersuite.google.com/) - `GOOGLE_API_KEY`

2. **Update the `.env` file**:
   ```bash
   # Add your actual API keys
   DEEPSEEK_API_KEY=your_actual_key_here
   OPENAI_API_KEY=your_actual_key_here
   # ... other keys ...
   
   # Disable demo mode
   DEMO_MODE=false
   ```

3. **Restart the application**:
   ```bash
   # Stop current instance
   pkill -f "python3 app.py"
   
   # Start with real AI
   source venv/bin/activate
   python3 app.py
   ```

### 🎯 Key Features to Try:

1. **Create a Workspace**: Click "Create New Workspace"
2. **Chat with AI**: Ask questions about code and get intelligent responses
3. **Generate Code**: Use the "Process" feature to create new files
4. **Terminal**: Use the integrated terminal for development
5. **File Management**: Upload, edit, and organize your project files
6. **Multiple Models**: Try different AI models to see their unique capabilities

### 📊 Current Status:

- ✅ Flask Application: Running on `http://localhost:5000`
- ✅ WebSocket Support: Real-time terminal and notifications
- ✅ Demo Mode: All features working with simulated AI responses
- ✅ File Operations: Full CRUD operations on workspace files
- ✅ Model Selection: 12 different AI models available
- ✅ Responsive UI: Modern interface with TailwindCSS

### 🔍 Troubleshooting:

**App not responding?**
```bash
# Check if running
curl http://localhost:5000

# Restart if needed
source venv/bin/activate && python3 app.py
```

**Want to see logs?**
```bash
tail -f app.log
```

**Need to reset demo mode?**
```bash
# Edit .env file
echo "DEMO_MODE=true" >> .env
```

### 🌟 Next Steps:

1. **Explore the Interface**: Try all the features in demo mode
2. **Test Different Models**: See how each AI model responds differently  
3. **Create Real Projects**: Use workspaces to organize your code
4. **Add API Keys**: When ready, configure real AI assistance
5. **Customize**: Modify the application for your specific needs

The application is fully functional and ready for development work! 🎉