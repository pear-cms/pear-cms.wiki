# How to configure the donation system
### For development purposes
1. Open the `.env` file and change **PAYPAL_MODE** to the following: `PAYPAL_MODE=sandbox`.
2. Go to [PayPal Developer - Applications](https://developer.paypal.com/developer/applications/) and register your new application and while you are at it you may wish to create a sandbox account for development purposes.
3. Add your **PAYPAL CLIENT ID** and **PAYPAL SECRET** to the `.env` file.
4. Go to `http://localhost/donate` and test your donation system. It should award one gold coin per dollar.

### For production purposes
1. Open the `.env` file and change **PAYPAL_MODE** to the following: `PAYPAL_MODE=live`.
2. Go to [PayPal Developer - Applications](https://developer.paypal.com/developer/applications/) and register your new application.
3. Add your **PAYPAL CLIENT ID** and **PAYPAL SECRET** to the `.env` file.
4. You can add `ERROR_LOGGING=true` to have any failed or attempted scam donation be logged to your database logs.