# React Dvops AWS

This project is a React application designed to demonstrate deployment on AWS EC2. Below are the details regarding the project setup, usage, and deployment. 

## Project Structure 

```
react_dvops_aws
├── public
│   └── index.html          # Main HTML file for the React application
├── src
│   ├── components
│   │   └── App.js          # Main component of the application
│   ├── index.js            # Entry point for the React application
│   └── index.css           # Global CSS styles
├── .github
│   └── workflows
│       └── deploy.yml      # GitHub Actions workflow for deployment
├── scripts
│   └── deploy.sh           # Shell script for deploying to AWS EC2
├── .gitignore              # Files and directories to be ignored by Git
├── package.json            # npm configuration file
└── README.md               # Project documentation
```

## Setup Instructions

1. Clone the repository:
   ```
   git clone git@github.com:anji88/react_dvops_aws.git
   cd react_dvops_aws
   ```

2. Install dependencies:
   ```
   npm install
   ```

3. Start the development server:
   ```
   npm start
   ```

## Usage

Once the development server is running, you can access the application at `http://localhost:3000`. You can modify the components in the `src/components` directory to customize the application.

## Deployment

To deploy the application to AWS EC2, you can use the provided shell script. Make sure to configure your AWS credentials and instance details in the `deploy.sh` script.

Run the deployment script:
```
bash scripts/deploy.sh
```

## License

This project is licensed under the MIT License.
