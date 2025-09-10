# AI Assistant

## Overview
AI Assistant is an interface to the OpenAI ChatGPT API. Think of a web browser and then think ai browser. AI Assistant is the beginning of that browser.

## Versions
- Version 1 **HyperLink** is pretty solid now
- Version 2 **Salvador** is on the way with image generation
- Version 3 **Socrates** with TextToSpeech

## File Structure
### UI Layer (`ui/`)
- **ClientApp.java** - Main UI layout and components
- **ClientAppController.java** - Handles UI interactions and events
- **AppConfig.java** - Configuration dialog UI to set Temperature, Tokens, Model and System Prompt
- **ConversationManager.java** - Conversation browser UI to load saved Conversations

### Controller Layer (`controller/`)
- **ConversationController.java** - Business logic for conversation operations
- **ConfigController.java** - Handles configuration management logic

### Model Layer (`model/`)
- **Message.java** - Individual message data
- **Conversation.java** - Conversation data structure
- **AppSettings.java** - Configuration/settings model

### Service Layer (`service/`)
- **ApiService.java** - OpenAI API communication 
- **ConfigService.java** - Persist/load app configuration
- **ConversationRepository.java** - Handle conversation file I/O

### Support (`template/`, `exception/`, `util/`)
- **HtmlTemplate.java** - HTML formatting for display
- **ApiException.java** - API-specific errors
- **ConfigurationException.java** - Config-related errors
- **ErrorHandler.java** - Centralized error handling
- **FileManager.java** - File system operations


## Contributing
Contributors and collaborators wanted.

## License
This project is licensed under the Apache License.
