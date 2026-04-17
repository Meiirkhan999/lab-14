# AI Report

Tool used: GitHub Copilot in VS Code

Prompt summary:
- Implement Lab 14 assignment files for React Native.
- Create `ContactsScreen`, `RegistrationScreen`, mock data generation, types, and documentation.
- Follow assignment structure and performance patterns.

Modifications and verification:
- Used assignment specification to create `Contact` type, mock data generator, and optimized `FlatList` screen.
- Created keyboard-aware registration form with validation and submit disabling.
- Verified code structure manually while writing and ensured no obvious syntax issues.

What I learned:
- `FlatList` performance is supported by stable keys, fixed item heights, and limited render batches.
- Keyboard management needs `KeyboardAvoidingView` and `TouchableWithoutFeedback` for a good mobile form UX.
