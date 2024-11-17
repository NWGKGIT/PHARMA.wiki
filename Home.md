# Pharmacy Management App
This is a simple pharmacy management app built with React Native and Expo. It uses SQLite for local database storage. The app helps you manage your pharmacy inventory, track product quantities, and keep an eye on expiration dates. It's still a work in progress, but the goal is to make it easy to organize and keep track of inventory in a small pharmacy setting.

Currently, the app lets you:
* Add, update, and delete inventory items
* See expiration dates for products
* Keep track of quantities on hand

## How to Get Started

To get this project running on your local machine and mobile device, follow these steps:

**1. Install Expo Go on Your Mobile Device**

* Download and install the Expo Go app from the App Store (iOS) or Google Play Store (Android).
* Once installed, open the Expo Go app and create an Expo account if you don't have one already. You'll need it to scan the QR code to run the app on your phone.

**2. Clone the Repository**

* Clone this repo to your local machine:

`git clone https://github.com/nwgkgit/pharma.git`

* Navigate into the project folder:

`cd pharma`

**3. Install Dependencies**

* Make sure you have Node.js installed. If not, [download and install it](https://nodejs.org/).
* Run the following command to install all the required libraries and dependencies:

`npm install`

* This will install React Native, Expo, and other necessary dependencies.

**4. Start the Development Server**

* Once the dependencies are installed, start the Expo development server:

`npx expo start`

* This will open a new tab in your browser with a QR code.

**5. Run on Your Mobile Device**

* Open the Expo Go app on your mobile device.
* Scan the QR code from the browser or terminal (you can also use the QR code scanner within Expo Go).
* Your app should load on your mobile device!

## Troubleshooting

If you run into any issues while setting up or running the app, you can check out the official Expo documentation for detailed guides and solutions: [Expo Docs](https://docs.expo.dev/)