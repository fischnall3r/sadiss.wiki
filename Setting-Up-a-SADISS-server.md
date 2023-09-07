While we are developing the SADISS system and it would be great to get more people involved, we do not have the capacities to provide SADISS accounts for everybody interested in learning more about it. 

While we strongly encourage you to set up your own SADISS environment, please note that only individuals with a certain level of technical proficiency should attempt to install it. Installing these software components requires knowledge of system administration, server setup, and software dependencies. Familiarity with command-line interfaces, package managers, and configuring environmental variables is essential. It's important to have a solid foundation in these technical areas to ensure a successful installation and setup of these tools for your project.

# How to set up a SADISS instance on your server

The server app uses [Laravel](https://laravel.com/docs/10.x/readme), a popular PHP framework. Laravel provides a set of tools and pre-built features for tasks like handling databases, routing web requests, and managing user authentication, making it easier to create robust and secure [API](https://en.wikipedia.org/wiki/API)s.

This page provides a simple guide to set up Laravel:

1. Prerequisites: Make sure you have PHP, Composer, and a database (e.g., MySQL) installed on your system.
2. Clone the Repository: Clone this repository to your local machine using git clone.
3. Install Dependencies: Navigate to the "server" directory and run composer install to install Laravel's required packages.
4. Configure Environment: Create a copy of the .env.example file and name it .env. Update the database and other configuration settings in this file according to your environment.
5. Generate Application Key: Run php artisan key:generate to generate a unique application key for security purposes.
6. Migrate the Database: Execute php artisan migrate to create the necessary database tables.

For more detailed documentation, refer to the [Laravel documentation](https://laravel.com/docs).

# How to build the SADISS client app

The mobile app utilizes [Ionic](https://ionicframework.com/docs/intro), a popular framework for building cross-platform mobile applications. Ionic simplifies mobile app development by offering a range of tools and pre-built features for tasks like UI design, data handling, and user authentication, making it easier to create robust and secure mobile apps.

Here's a straightforward guide to setting up your Ionic app:

1. Prerequisites: Ensure you have Node.js and npm (Node Package Manager) installed on your system.
2. Clone the Repository: Clone this repository to your local machine using git clone.
3. Install Dependencies: Navigate to the "app" directory and run npm install to install the required packages for your Ionic app.
4. Configure Environment: If needed, set up environment variables or configuration files according to your specific app requirements.
5. Build and Launch: Use the Ionic CLI to build and launch your app on your desired platform (e.g., iOS or Android). You can do this with commands like ionic build and ionic serve for testing on a web browser.
6. Test on Devices: To test your app on actual mobile devices, follow the Ionic documentation's instructions for device deployment.

For more detailed documentation, please refer to the [Ionic documentation](https://ionicframework.com/docs/intro).

# Can you set it up for me?

We're happy to assist you in any way possible, whether it's guiding you through the setup process or taking care of the installation for you.  Please do keep in mind that our dedicated support services are available, and they do come with associated costs. Don't hesitate to reach out to us at `hello🐡lukasbindeus•com`, and we'll be glad to discuss the details with you.

