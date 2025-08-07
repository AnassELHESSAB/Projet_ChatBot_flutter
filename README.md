# Buga AI - School Project

A simple Flutter chatbot app that connects to OpenAI's ChatGPT API.

## Features
- Real-time chat interface
- OpenAI GPT-3.5 integration
- Error handling
- Clean UI

## Setup
1. Clone repository
2. Create `.env` file with `OPENAI_API_KEY=your_key`
3. Run `flutter pub get`
4. Run `flutter run`

## Dependencies
- http: ^0.13.5
- flutter_dotenv: ^5.1.0

## Project Structure

lib/
├── main.dart
├── screens/
│ └── chat_screen.dart
├── services/
│ └── api_service.dart
└── widgets/
└── message_bubble.dart