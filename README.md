# GitHub User Info App
## Description
This application allows users to retrieve the account creation date of a GitHub user by entering their username and an optional token.

## Features
- Input field for GitHub username
- Optional input field for token
- Button to fetch and display the account creation date
- Error handling for failed API requests
- Caching of the last successful lookup in localStorage
- Form repopulation on page load with the last successful lookup data

## Round 2 Updates
- Cached the last successful lookup in localStorage under "github-user-${seed}"
- Repopulated the form with the cached data on page load

## Installation
Simply open the `index.html` file in a web browser to run the application.

## Usage
1. Enter the GitHub username in the designated field.
2. Optionally, input a token if required.
3. Click the "Get Account Creation Date" button to retrieve and display the account creation date.

## Technologies Used
- Bootstrap v5.1.3 (https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css)
- Bootstrap JS Bundle v5.1.3 (https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/js/bootstrap.bundle.min.js)

## License
MIT