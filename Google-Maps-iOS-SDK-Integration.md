**Creating API Keys**

We need some API keys for the Google Maps SDK and the Google APIs we’ll be using. 

**How to create a new key**
Log in to the [Google Developers Console](https://console.developers.google.com/) with a google account. Click on Create Project, name your project, and click Create:

Select APIs & auth -> APIs-> Enabled APIs.  We need to enable the following 3 APIs.
* Google Maps SDK for iOS
* Google Places API Web Service
* Google Maps Directions API

Disable everything other that the above mentioned ones.

Now select **Credentials** under **APIs & auth** in the left pane menu. Click Create new key, and then click iOS key to create the Google Maps SDK key. Enter the project’s bundle identifier and click Create to generate API KEY for iOS.

**To Retrieving Current Location**
* Enable myLocation property of GMSMapView. This property is observable using KVO.

**From Our Side:**

We have created a google account for the same.

**Gmail:** BinWatch.ReapBenefit@gmail.com
**Password:** Will be given later

A project is created with the name **BinWatch-ReapBenefit** for API Key, which is available at **APIs and Auth->Credentials**