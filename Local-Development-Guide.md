## 1\. Firebase CLI

Before doing any local development, make sure that you have the latest version of the Firebase CLI installed. 

```shell
# Install the CLI
npm install -g firebase-tools

# Log in to Firebase
firebase login
```

If you run into any issues installing the Firebase CLI, check out [the official documentation](https://firebase.google.com/docs/cli).

## 2\. Cloning the Repository and Initializing the project

Next, clone the repository.

```shell
# Clone the repository
git clone git@github.com:GreenhouseStudios/sourcery-web-app.git

# Open the repository
cd sourcery-web-app
```

Before initializing the project, make sure that you've logged in through the Firebase CLI (see step #1). Otherwise, project initialization will fail. 

```shell
# Choose the emulator project environment
firebase use sourcery-dev
```

Finally, install the dependencies and import the cloud functions by using the `init` script.

```shell
# Initialize the project (only needed the first time!)
yarn run init
```

## 3\. Local Development

There are two options for local development. The first runs a local web server, but utilizes our staging environment (`sourcery-dev`) for **authentication**, **database**, **storage**, and **cloud functions**.

### 3a. Using the Staging Environment

```
# Run the local web server
yarn run dev
```

### 3b. Using the Firebase Emulators

The Firebase emulators allow you to simulate the production environment on your local machine. This includes **authentication**, **database**, **storage**, and **cloud functions**.

```
# Run the Firebase emulators
yarn run local
```

## Video Demonstration
<![CDATA[
<div style="position: relative; padding-bottom: 41.64256795835743%; height: 0;"><iframe src="https://www.loom.com/embed/1708b764516349b0a6c6e411fdaee5d0" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"></iframe></div>
]]>
