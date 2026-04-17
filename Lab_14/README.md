# Lab 14: Lists & User Input

Student Name: ____________________
Student ID: ______________________
Date: ___________________________

## Overview
This lab contains two tasks:
- `Lab_14/task1/`: FlatList Contacts screen implementation with mock data, virtualization, pull-to-refresh, and performance optimizations.
- `Lab_14/task2/`: Registration screen implementation with keyboard avoidance, input validation, and responsive form flow.

## Optimization Notes
- `FlatList` is used in `task1` to virtualize rendering and keep scrolling smooth.
- `getItemLayout`, `initialNumToRender`, `maxToRenderPerBatch`, `windowSize`, and `removeClippedSubviews` are configured for performance.
- `KeyboardAvoidingView` and `TouchableWithoutFeedback` are used in `task2` to manage keyboard interaction and dismiss on outside tap.

## Submission Files
- `Lab_14/task1/src/types.ts`
- `Lab_14/task1/src/utils/mockData.ts`
- `Lab_14/task1/src/screens/ContactsScreen.tsx`
- `Lab_14/task2/src/screens/RegistrationScreen.tsx`
