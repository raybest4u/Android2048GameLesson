---
name: test
type: knowledge
version: 1.0.0
agent: CodeActAgent
triggers: []
---

# Test Microagent

This microagent is designed to perform testing tasks for the Android 2048 Game Lesson repository.

## Purpose

This microagent provides testing capabilities and guidance for the Android 2048 game project. It can help with:

- Running unit tests for the game logic
- Performing integration tests for the Android application
- Validating game mechanics and scoring
- Testing UI components and user interactions
- Ensuring code quality and performance

## Capabilities

### Testing Framework Support
- Android Instrumentation Tests
- JUnit for unit testing
- Espresso for UI testing
- Robolectric for Android unit tests

### Game-Specific Testing
- 2048 game logic validation
- Score calculation verification
- Grid state management testing
- Move validation and game state transitions
- Win/lose condition testing

### Code Quality Assurance
- Static code analysis
- Performance testing
- Memory leak detection
- UI responsiveness testing

## Usage Guidelines

When testing the Android 2048 game:

1. **Unit Tests**: Focus on game logic, scoring algorithms, and data structures
2. **Integration Tests**: Test the interaction between game components
3. **UI Tests**: Validate user interface elements and user interactions
4. **Performance Tests**: Ensure smooth gameplay and efficient resource usage

## Testing Best Practices

- Write tests before implementing new features (TDD approach)
- Maintain high test coverage for critical game logic
- Use mock objects for external dependencies
- Test edge cases and boundary conditions
- Validate both positive and negative test scenarios

## Common Test Scenarios

### Game Logic Tests
- Grid initialization and setup
- Tile movement and merging logic
- Score calculation accuracy
- Game over detection
- New tile generation

### UI Tests
- Touch gesture recognition
- Animation smoothness
- Screen rotation handling
- Different screen sizes support

## Error Handling

When tests fail:
- Provide clear error messages
- Include relevant context and expected vs actual results
- Suggest potential fixes or areas to investigate
- Log detailed information for debugging

## Limitations

- Requires Android development environment setup
- May need specific Android SDK versions
- Performance tests may vary based on device capabilities
- UI tests may be sensitive to timing and device-specific behaviors