# Quickstart: ROS 2 Robotics Education Module

## Prerequisites

- Node.js (version 18 or higher)
- npm or yarn package manager
- Git
- A modern web browser

## Setup Instructions

### 1. Clone the Repository
```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Install Dependencies
```bash
npm install
# or
yarn install
```

### 3. Start Development Server
```bash
npm run start
# or
yarn start
```

This will start the Docusaurus development server at `http://localhost:3000`.

### 4. Access the Module
Navigate to `http://localhost:3000/docs/modules/ros2-robotics` to access the ROS 2 Robotics Education Module.

## Running Tests
```bash
# Run unit tests
npm run test

# Run end-to-end tests
npm run e2e
```

## Building for Production
```bash
npm run build
```

## Deployment to GitHub Pages
```bash
npm run deploy
```

## Adding New Content
1. Create new markdown files in `docs/modules/ros2-robotics/`
2. Update the sidebar configuration in `sidebar.js`
3. Ensure content follows the established structure and educational approach

## Local Development Tips
- Use `npm run start` for live reloading during development
- Content changes will automatically refresh in the browser
- Check the console for any build errors or warnings
- Use the Docusaurus CLI for generating new components: `npx docusaurus <command>`