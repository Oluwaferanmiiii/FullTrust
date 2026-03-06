# Quick Start Guide - FullTrust

**RAG Implementation for LLM Engineering Week 5**

## 5-Minute Setup

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Setup Environment
```bash
copy .env.example .env
# Edit .env and add your OpenAI API key
```

### 3. Launch Application
```bash
python gradio_app.py
```

### 4. Access the Demo
Open **http://localhost:7860** in your browser

## 🎯 What You Get

### AI Analysis Tab
- Enter user profile information
- Get GPT-4 powered trust assessment
- View risk factors and recommendations
- See blockchain verification status

### Fraud Detection Tab
- Scan wallet addresses for fraud patterns
- Real-time risk alerts
- Behavioral analysis results
- Severity classification

### Dashboard Tab
- Comprehensive trust metrics
- Blockchain activity history
- System performance stats
- Recent trust events

## Test with Demo Data

### Quick Test Profile
```
Name: John Doe
Email: john.doe@example.com
Wallet: 0x1234567890123456789012345678901234567890
Documents: passport,driver_license,utility_bill
Transactions: 50
KYC Level: advanced
```

### Fraud Detection Test
```
Wallet: 0x1234567890123456789012345678901234567890
Activity: Recent unusual login patterns detected
```

## Troubleshooting

### Common Issues

**"OpenAI API key not found"**
- Make sure you copied `.env.example` to `.env`
- Add your actual OpenAI API key to `.env`
- Restart the application

**"Module not found" errors**
- Run `pip install -r requirements.txt` again
- Make sure you're using Python 3.8+
- Try creating a fresh virtual environment

**"Port already in use"**
- Change port: `GRADIO_SERVER_PORT=7861 python gradio_app.py`
- Or close other applications using port 7860

**"Connection timeout"**
- Check your internet connection
- Verify OpenAI API key is valid
- Try running the application again

## Features Demonstration

### 1. Trust Profile Analysis
1. Go to **AI Analysis** tab
2. Fill in profile information
3. Click **Analyze Trust Profile**
4. Watch AI process your data in real-time
5. Review comprehensive trust assessment

### 2. Fraud Detection
1. Navigate to **Fraud Detection** tab
2. Enter wallet address and activity
3. Click **Start Fraud Scan**
4. View risk alerts and recommendations
5. Monitor system health metrics

### 3. Dashboard Overview
1. Click **Dashboard** tab
2. Press **Refresh Dashboard**
3. Review trust statistics
4. Check blockchain records
5. Monitor system performance

## Expected Results

### Trust Score Analysis
- **Score Range**: 0-100
- **Risk Levels**: Low/Medium/High
- **Confidence**: 0-100%
- **Recommendations**: Actionable insights

### Fraud Detection
- **Risk Score**: 0-100%
- **Alert Severity**: Low/Medium/High
- **Response Time**: <100ms
- **Pattern Recognition**: Behavioral analysis

### Dashboard Metrics
- **Trust History**: Timeline of scores
- **Blockchain Records**: Transaction hashes
- **System Health**: Performance indicators
- **Activity Summary**: Recent events

## Learning Objectives Met

### RAG Implementation
- **Knowledge Base**: Document processing and storage
- **Retrieval**: Semantic search algorithms
- **Generation**: GPT-4 powered responses
- **Augmentation**: Context-enhanced prompts

### Course Integration
- **Python Ecosystem**: Matches course tech stack
- **Gradio Interface**: Familiar from course exercises
- **OpenAI Integration**: API usage patterns
- **Business Application**: Real-world use case

### Technical Skills
- **API Integration**: External service connections
- **Data Processing**: Structured analysis
- **User Interface**: Interactive web apps
- **Error Handling**: Robust error management

## Next Steps

### Customization Options
- Modify AI prompts in `gradio_app.py`
- Adjust risk thresholds and scoring
- Add new analysis features
- Integrate additional data sources

### Advanced Features
- Add real database persistence
- Implement user authentication
- Connect to actual blockchain
- Add more visualization types

### Deployment Options
- **Hugging Face Spaces**: Free hosting
- **Railway**: Container deployment
- **Heroku**: Platform-as-a-service
- **Vercel**: Static site hosting

## Support

### Getting Help
- **Course Materials**: Check week5 notebooks
- **Documentation**: Review inline comments
- **Community**: Ask in course Discord
- **Issues**: Report bugs on GitHub

### Success Indicators
- Application starts without errors  
- All tabs load properly  
- AI analysis returns results  
- Fraud detection works  
- Dashboard shows statistics  
- No console errors  

---

You're ready to demonstrate your RAG implementation!

The FullTrust application showcases advanced AI-powered trust verification with real-time fraud detection, perfect for your LLM Engineering Week 5 presentation.
