# oddball-code-challenge-repo-1773175374004-arias-mobile-engineer

# Coding Challenge

## Problem Description
Hello Caressa, this challenge is designed for the Mobile Engineer position. As a candidate applying for a senior level role, you are expected to demonstrate your expertise in mobile application development. Your task will involve working with a sample mobile application codebase to identify and fix issues while implementing new features.

## Requirements
- You will be provided with a mobile application starter code that contains intentional bugs.
- Your goal is to identify and resolve these bugs, as well as implement a new feature to enhance the user experience.
- The new feature will involve adding a simple user authentication flow that allows users to log in using their email and password.
- Ensure that the application adheres to best practices in mobile development.

## Technical Specifications
- The code is written in React Native.
- You must fix the intentional bugs in the provided files.
- You should use the latest libraries and frameworks suitable for mobile development.
- The challenge must be completable within 90 minutes.

## Starter Files

### File 1: App.js
```javascript
import React from 'react';
import { StyleSheet, Text, View } from 'react-native';
import Login from './Login';

const App = () => {
  return (
    <View style={styles.container}>
      <Text>Welcome to the Mobile App!</Text>
      <Login />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#F5FCFF',
  },
});

export default App;
```

### File 2: Login.js  
```javascript
import React, { useState } from 'react';
import { StyleSheet, TextInput, Button, View } from 'react-native';

const Login = () => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  const handleLogin = () => {
    // Intentional bug: No validation for email or password
    console.log(`Email: ${email}, Password: ${password}`);
  };

  return (
    <View style={styles.loginContainer}>
      <TextInput
        style={styles.input}
        placeholder="Email"
        value={email}
        onChangeText={setEmail}
      />
      <TextInput
        style={styles.input}
        placeholder="Password"
        value={password}
        onChangeText={setPassword}
        secureTextEntry={true}
      />
      <Button title="Login" onPress={handleLogin} />
    </View>
  );
};

const styles = StyleSheet.create({
  loginContainer: {
    width: '80%',
  },
  input: {
    height: 40,
    borderColor: 'gray',
    borderWidth: 1,
    marginBottom: 20,
    paddingHorizontal: 10,
  },
});

export default Login;
```

### File 3: utils.js
```javascript
// Utility functions for the application
export const isEmailValid = (email) => {
  // Intentional bug: Incorrect regex for email validation
  const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return regex.test(email);
};

export const isPasswordValid = (password) => {
  // Intentional bug: Password length check is incorrect
  return password.length >= 5; // Should be at least 6 characters
};
```

## Sample Data
No sample data is required for this challenge.

## Evaluation Criteria
- Correctness: All bugs must be fixed, and the new feature should work as intended.
- Code Quality: The code should adhere to best practices, including readability and maintainability.
- Functionality: The application should run without errors, and the authentication feature should function correctly.

## Submission Instructions
Please submit the fixed code as a zip file containing the updated `App.js`, `Login.js`, and `utils.js` files. Ensure that your code is well-documented. 

Thank you, and good luck!