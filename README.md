# Flutter RSS Feed Viewer

## Overview

This project is a simple Flutter application that fetches and displays data from an online XML (RSS-like) feed. It demonstrates how to make HTTP requests and display dynamic content in a Flutter app.

The app retrieves XML data from a remote URL and displays it on the screen in a scrollable view.

---

## Features

* Fetch data from a remote server using HTTP
* Display XML content in the app
* Automatic data loading on app start
* Scrollable view for large content
* Simple and clean user interface

---

## Technologies Used

* Flutter
* Dart
* HTTP package (`http`)

---

## Project Structure

* `main.dart`

  * Contains the entire application logic
  * Includes:

    * `MyApp`: Root widget
    * `RSSPage`: Handles fetching and displaying data

---

## How It Works

1. The app starts with the RSSPage.
2. When the page loads, the `initState()` method is called.
3. The `fetchData()` function sends an HTTP GET request to:

   ```
   https://www.w3schools.com/xml/note.xml
   ```
4. The response (XML data) is stored and displayed on the screen.
5. The content is wrapped in a scrollable view for better readability.

---

## How to Run

1. Install Flutter on your system.
2. Add the HTTP dependency in `pubspec.yaml`:

   ```
   dependencies:
     http: ^0.13.0
   ```
3. Replace the content of `main.dart` with this code.
4. Run the following command:

   ```
   flutter run
   ```
5. Launch the app on an emulator or physical device.

---

## Future Improvements

* Parse XML and display structured data
* Add loading indicators and error handling
* Support multiple RSS feeds
* Improve UI/UX design
* Add refresh functionality

---

## Student Information

* Name: Sidharth Tripathi
* Roll Number: 23EACCA047
* Branch: Al
* Batch: BETA
