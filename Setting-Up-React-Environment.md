## Setting Up React Environment 🚀

### Step 1: Install Node.js and npm 🖥️

1. **Go to the Node.js website**:  
   Open your browser and visit [Node.js Download](https://nodejs.org/).  
   Download the **LTS** (Long Term Support) version for stability.

2. **Install Node.js**:  
   Run the installer and follow the instructions to install both Node.js and npm.

3. **Check installation**:  
   Open your terminal and run:

   ```bash
   node -v
   ```

   This will show the installed version of Node.js, confirming the installation.

---

### Step 2: Install Create React App 🚀

1. **Install Create React App globally**:

   ```bash
   npm install -g create-react-app
   ```

2. **Create a new React project**:

   ```bash
   npx create-react-app my-app
   ```

   Replace `my-app` with your desired project name.

---

### Step 3: Navigate to Your Project Folder 📂

Move into the folder where your React app is created:

```bash
cd my-app
```

---

### Step 4: Start the React Development Server 🔥

1. **Run the development server**:

   ```bash
   npm start
   ```

2. **Open the app in your browser** at:

   ```
   http://localhost:3000
   ```

---

### Step 5: Exploring the Project Files 🧐

- **public/index.html**: The main HTML page.
- **src/App.js**: The main React component to start building your app.
- **src/index.js**: Where React is connected to the HTML.

---

### Step 6: Install Additional Libraries (Optional) 🛠️

1. **React Router** (for navigation):

   ```bash
   npm install react-router-dom
   ```

2. **Axios** (for HTTP requests):

   ```bash
   npm install axios
   ```

3. **React Bootstrap** (for UI components):

   ```bash
   npm install react-bootstrap bootstrap
   ```

---

### Step 7: Edit Your First React Component ✏️

Open `src/App.js` and change the text inside the `h1` tag:

Before:

```jsx
function App() {
  return <h1>Welcome to React</h1>;
}
```

Change it to:

```jsx
function App() {
  return <h1>Hello, React World! 🌍</h1>;
}
```