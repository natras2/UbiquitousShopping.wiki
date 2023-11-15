This repository contains all the elements compounding the solution for the project. 

As described in the [Software components](Software-components) page, there are 6 microservices that works as backend web-server, 2 client applications and an embedded system component. The code of the repository is organized accordingly.

## Repository structure
The structure of the code in the `main` branch is described hereafter.

### Folder `/documentation`

This subfolder contains images, codes and any other media file in support to the documentation deployed to GitHub Wiki.

### Folder `/server`

This subfolder contains the implementing source code for the backend microservices and API endpoints involved in our project.

Specifically, the application is divided in 8 subfolders, one for the database configuration file, one for the model files and six for the microservice (in brackets) we've identified:

- `/auth` (Authentication service)
- `/shopping` (Shopping service)
- `/account` (Account management service)
- `/checkout` (Checkout service)
- `/store` (Store management service)

This division is meant at confining as much as possible the scope of interoperating functions within the same microservice.

### Folder `/client-apps`
This subfolder contains the implementing source code for the client applications involved in our project. 

## Development

The client applications have been developed as a Progressive Web App and they have been coded in React. 

The backend web-server is written in Node.js, and uses the Express.js framework. This project relies on the [Sequelize](https://github.com/sequelize/sequelize) library to ease the interactions with the MySql database.

## Deployment

The deployment of the client apps involves the shared access to a single application for both Customers and Sales assistants: in a Production environment may be worth of consideration a separate deployment for the two application, to ensure data encapsulation. It is delivered using GH Pages, through a dedicated branch that contains the code of the application, build for deployment.

The process of deployment to GH Pages is triggered running:

```
npm run deploy
```
which excecutes the following commands:
```
npm run build
gh-pages -d build
```

The web server is delivered to Google Cloud through a CI/CD (Continuous Integration/Continuous Delivery) mechanism, triggered by GH Actions any time an edit to the source code is pushed to this subfolder. The source code is build to deployment, deployed as an Artifact to Google Cloud Artifact Registry and then runned by Google Cloud Run.

The database is hosted on Google Cloud as a PaaS instance of Cloud SQL.

## Future releases
The solution will be presented and discussed supported by a demo. This demo is meant to grow and include additional feature according to the following schedule:

| Version | Name | Features | Time span |
| --- | --- | --- | --- |
| v0.0 | Demo | Client apps UI; Authentication, basic Account and Store management functionalities, Shopping APIs | - |
| v1.0 | MVP | Improvement of Client apps UI; Additional functionalities for Account and Store management, implementation of Checkout service | 2/3 months|
| v1.5 | Alpha | Improvement of Client apps UI; Implementation of the Cart History service | 30 days |
