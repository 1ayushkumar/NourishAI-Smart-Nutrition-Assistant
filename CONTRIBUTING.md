# Contributing to NourishAI

Thank you for your interest in contributing to NourishAI! This document provides guidelines and information for contributors.

## 🤝 How to Contribute

### 1. Fork the Repository
- Fork the repository on GitHub
- Clone your fork locally
- Add the original repository as upstream

```bash
git clone https://github.com/yourusername/NourishAI-Smart-Nutrition-Assistant.git
cd NourishAI-Smart-Nutrition-Assistant
git remote add upstream https://github.com/1ayushkumar/NourishAI-Smart-Nutrition-Assistant.git
```

### 2. Set Up Development Environment

#### Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp ../.env.example .env
# Edit .env with your configuration
```

#### Frontend Setup
```bash
cd frontend
npm install
```

### 3. Create a Feature Branch
```bash
git checkout -b feature/your-feature-name
```

### 4. Make Your Changes
- Write clean, readable code
- Follow the existing code style
- Add tests for new functionality
- Update documentation as needed

### 5. Test Your Changes
```bash
# Backend tests
cd backend
python -m pytest

# Frontend tests
cd frontend
npm test
```

### 6. Commit Your Changes
```bash
git add .
git commit -m "feat: add your feature description"
```

### 7. Push and Create Pull Request
```bash
git push origin feature/your-feature-name
```

Then create a pull request on GitHub.

## 📝 Development Guidelines

### Code Style

#### Python (Backend)
- Follow PEP 8 style guide
- Use type hints where possible
- Write docstrings for functions and classes
- Use meaningful variable and function names

#### JavaScript/React (Frontend)
- Use ESLint and Prettier for formatting
- Follow React best practices
- Use functional components with hooks
- Write meaningful component and variable names

### Commit Messages
Use conventional commit format:
- `feat:` for new features
- `fix:` for bug fixes
- `docs:` for documentation changes
- `style:` for formatting changes
- `refactor:` for code refactoring
- `test:` for adding tests
- `chore:` for maintenance tasks

### Testing
- Write unit tests for new functions
- Write integration tests for API endpoints
- Test frontend components
- Ensure all tests pass before submitting PR

## 🐛 Reporting Issues

### Bug Reports
Include:
- Clear description of the issue
- Steps to reproduce
- Expected vs actual behavior
- Environment details (OS, Python/Node version)
- Screenshots if applicable

### Feature Requests
Include:
- Clear description of the feature
- Use case and benefits
- Possible implementation approach

## 📋 Development Setup Details

### Environment Variables
Required for development:
```env
MONGODB_URL=mongodb://localhost:27017/nutrient_db
GEMINI_API_KEY=your_gemini_api_key
USDA_API_KEY=your_usda_api_key
JWT_SECRET_KEY=your_jwt_secret_key
```

### Database Setup
- Install MongoDB locally or use MongoDB Atlas
- Run database initialization scripts if needed

### API Keys
- Get Gemini API key from Google AI Studio
- Get USDA API key from FoodData Central
- Add keys to your .env file

## 🔒 Security

- Never commit API keys or secrets
- Use environment variables for sensitive data
- Report security vulnerabilities privately
- Follow security best practices

## 📚 Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [React Documentation](https://reactjs.org/)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [Gemini AI Documentation](https://ai.google.dev/)

## 💬 Getting Help

- Create an issue for questions
- Join our community discussions
- Check existing issues and documentation first

## 📄 License

By contributing, you agree that your contributions will be licensed under the MIT License.

Thank you for contributing to NourishAI! 🙏
