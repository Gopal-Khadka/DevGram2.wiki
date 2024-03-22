# DevGram Installation Guide

This guide provides step-by-step instructions on how to set up and install DevGram—a social media platform designed exclusively for developers. Before proceeding with the installation, please ensure that you have the following prerequisites:

- Node.js (version 18 or above) and npm (Node Package Manager) installed on your machine.
- MongoDB database server installed and running.
- Google and GitHub developer accounts (for authentication purposes).

## Step 1: Clone the Repository

1. Open your terminal or command prompt.
2. Change the current working directory to the location where you want to clone the repository.
3. Run the following command to clone the repository:

```shell
git clone https://github.com/Gopal-Khadka/devgram.git
```

4. Change the directory to the project's root folder:

```shell
cd devgram
```

## Step 2: Install Dependencies

1. In the project's root folder, run the following command to install the dependencies for the backend:

```shell
npm install
```

2. Change the directory to the client folder:

```shell
cd client
```

3. Run the following command to install the dependencies for the frontend:

```shell
npm install
```

## Step 3: Configure the Environment Variables

1. In the project's root folder, create a `.env` file.
2. Open the `.env` file in a text editor.
3. Add the following environment variables and configure them according to your setup:

```plaintext
DB_HOST=your_mongodb_host
DB_USER=your_mongodb_username
DB_PASSWORD=your_mongodb_password
DB_NAME=devgram
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
```

Make sure to replace `your_mongodb_host`, `your_mongodb_username`, `your_mongodb_password`, `your_google_client_id`, `your_google_client_secret`, `your_github_client_id`, and `your_github_client_secret` with your actual values.

## Step 4: Set Up the Database

1. Ensure that your MongoDB database server is running.
2. Create a new database named `devgram` (or the name you specified in the `.env` file).
3. Import the database schema by running the following command in the project's root folder:

```shell
npm run db:import
```

This command will create the necessary tables and relationships in the database.

## Step 5: Start the Application

1. In the project's root folder, run the following command to start the backend server:

```shell
npm run server
```

2. Open a new terminal or command prompt window, change the directory to the client folder:

```shell
cd client
```

3. Run the following command to start the frontend development server:

```shell
npm start
```

4. The DevGram application should now be running. Access it by visiting `http://localhost:3000` in your web browser.

Congratulations! You have successfully installed DevGram on your local machine. Enjoy connecting with fellow developers and exploring the developer community on DevGram! 🎉🚀