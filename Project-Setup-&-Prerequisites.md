## 1. Prerequisites

Before starting, make sure you have the following installed on your machine:

### Visual Studio Code

### Node.js
- **Check if installed:**  
  ```bash
  node -v

### Git
- **Check if installed:**  
  ```bash
  git --version


---

## 2. Creating an Angular Project in VS Code

Once the prerequisites are installed, you can set up your Angular project.

### 2.1 Install Angular CLI

Angular CLI helps you create and manage Angular projects easily

- **Install Angular:**  
  ```bash
  npm install -g @angular/cli

- **Check installation:**  
  ```bash
  ng version

This will show the Angular CLI version and other environment info.


### 2.2 Create a new Angular project
- **Run the following command:**  
  ```bash
  ng new lifeos-app

You will see some interactive prompts.

For example: **Which stylesheet format would you like to use?**

You can choose between:

- CSS  
- SCSS  
- Sass  
- Less  
- Stylus  

**Recommended: SCSS** – SCSS provides features like variables, nesting, and better structure, which are very useful for larger and more complex projects.

After answering these questions, Angular CLI will generate the project structure and install all required dependencies.

---

## 2.3 Run the Application Locally

Start the development server:

`ng serve`

- Open your browser and go to `http://localhost:4200`  
- The application will automatically reload when you change any source files  

At this point, the Angular application is running locally and ready for development.

