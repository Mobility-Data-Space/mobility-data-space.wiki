**Please be aware that your company signed a contract with the Mobility Data Space and that you as person is known to the MDS as the technical contact person within your company.**

In order to receive an MDS Connector Certificate for your Connector (for productive and test environment), simply register at https://registration.mobility-dataspace.eu and log in with your chosen credentials

<img src="https://user-images.githubusercontent.com/91048868/221538489-42eb872d-db6a-4e49-b325-7d155079b32d.jpg" alt="Registration Page" height=400>)

# Secure account with 2FA (Two-Factor-Authentication)
You will be asked to secure your account by 2FA and to verify your email-address.

<img src="https://user-images.githubusercontent.com/91048868/221539384-cea5601d-940c-4863-a366-6dd88e9a682b.jpg" alt="OTP Page" height=400>

There are many 2FA applications for mobile devices, but we recommend the use of Google Authenticator ([iOS](https://apps.apple.com/de/app/google-authenticator/id388497605), [Android](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2)) or freeOTP ([iOS](https://apps.apple.com/us/app/freeotp-authenticator/id872559395), [Android](https://play.google.com/store/apps/details?id=org.fedorahosted.freeotp&hl=de&gl=US)) that are free available for Android devices or iPhones. Once you have downloaded and started the app you can scan the QR code shown on the registration website.

Whenever you log in from now on, you will be asked for the second authentication factor by the website. Therefore, open your chosen app, click on the truzzt entry and enter the provided code into the field on the website. 

# Verification of Identity
Before you can access the certificate, you are required to verify your identity with the MDS. The verification process is currently carried out manually. As soon as you are verified, you will receive an email.

<img src="https://user-images.githubusercontent.com/91048868/221542094-f048b8f3-c726-4647-9c0f-44ab1b810ab2.jpg" alt="Mobility Data Space Access" height=400>

# Issue Certificate

## MDS test environment
To obtain a certificate for the _MDS Test environment_ please toggle the mode in the upper right corner _Test Mode_ first.
<img src="https://user-images.githubusercontent.com/91048868/221902606-e65ec3ed-8886-487f-b007-9cc63acbc8d0.jpg" alt="DAPS Test Mode Toggle" width=1000>

Then enter the domain of your connector (e.g. `test.connector.com`) and press <kbd>Download</kbd>. You will need the p12. certificate inside the downloaded zip file to properly configure your connector at the next step. 
<img src="https://user-images.githubusercontent.com/91048868/221903799-7d05fd6a-1ed1-4052-8770-30a70be26cbc.jpg" alt="DAPS Test Mode" height=300>

Note: the default certificate password is **password**.

## MDS productive environment
To obtain a certificate for the _MDS Productive Environment_ please toggle off the test mode
<img src="https://user-images.githubusercontent.com/91048868/221907012-1c84462e-4ecf-451b-9ba4-d3c3712e5230.jpg" alt="DAPS Test Mode Toggle" width=1000>

Then enter the domain of your connector (e.g. `connector.com`) and press <kbd>Download</kbd>. You will need the p12. certificate inside the downloaded zip file to properly configure your connector at the next step.
<br><br>
_Be Aware: During interim operation, the URL was not validated by DAPS. Now the field `referringConnector` of a DAT will be checked in the productive environment to increase system security. Please make sure that your connector domain is correct and provided without a protocol, i.e. without `https://`._

<img src="https://user-images.githubusercontent.com/91048868/221904553-8fa593ba-2e6e-46ee-bdff-a92ea715f435.jpg" alt="DAPS Productive Mode" height=300>