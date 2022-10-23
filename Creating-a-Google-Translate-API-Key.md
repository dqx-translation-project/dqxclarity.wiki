This will cover all the steps required to get set up with Google's Cloud Translate API service in order to use the Translate dialog feature in `dqxclarity`.

## Requirements

  - A valid credit card
    - This service costs nothing for the first 500,000 characters per month, but if you go over this limit, it will start to cost. 500,000 characters is a lot and unless you're spending 10+ hours a day doing only story content, you are more than fine with this limit. Pricing for this service can be found [here](https://cloud.google.com/translate/pricing) if you're interested. `dqxclarity` uses the "Cloud Translation - Basic" services.

## Creating your Google project

- Navigate to https://console.cloud.google.com/
- If you aren't logged in to a Google account, you will be prompted to log in
- In the top menu, click "Select a project"

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/select_project.png">

- Click "NEW PROJECT"

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/new_project.png">

- Give the project a name recognizable to you: "DQX Translation" or something

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/name_your_project.png" >

- This will take you back to the main dashboard

## Set up your billing account

- Type "translate" at the top and select "Cloud Translation API"

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/search_translate.png" >

- Click "Enable" to enable the Cloud Translation API for your project

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/cloud_translation_api_image.png" >

- You will be prompted to link a billing account to your newly created project. This links a credit card (or other form of payment) to the project because you're using a billable service. For this use case, we need to set up a billing account, but will also be setting up some alerts on the account to let us know when we are about to spend money. Click "ENABLE BILLING".

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/billing_required.png" >

- Click "MANAGE BILLING ACCOUNTS"

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/manage_billing_accounts.png" >

- Click "CREATE ACCOUNT"

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/create_billing_account.png" >

- Name your billing account something meaningful to you (like: "my credit card" or something) and select your country, then click "CONTINUE"

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/create_new_billing_account.png" >

- If you're using an existing Google account with existing payment methods linked to it, you will be prompted to use an existing payment method. If not, you will need to create one here

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/payment_methods.png" >

- Once you have filled this out, click "SUBMIT AND ENABLE BILLING"
- This will take you to the billing screen (if not, click the hamburger menu > Billing)

## Setting up billing alerts

- You are probably concerned with actually being billed by using this. You can set up billing alerts to let you know when things happen within your billing account (like when you're going to be charged)
- From the billing screen, click on "Budgets & alerts"

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/budgets_and_alerts.png" >

- Click "CREATE BUDGET"

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/create_budget.png" >

- Give your budget alert a name ("DQX Translation Costs" or something)
- For services, I would leave everything selected as I want to know if I am being billed for anything
- Leave discounts and promotions checked
- Click "NEXT"

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/alert_scope.png" >

- For amount, put a penny (or whatever the absolute lowest amount is in your currency) and click "NEXT"

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/alert_amount.png" >

- For thresholds, I want to know when I am about to be charged as well as knowing _if_ I will be charged. Set your thresholds to something like this:

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/alert_actions.png" >

- Keep "Email alerts to billing admins and users" checked and click "FINISH"

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/alert_notifications.png" >

## Enabling the Translation API

- Now, we need to go enable the Cloud Translate API service onto the project we made. Type "translate" at the top and click "Cloud Translation API"

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/search_translate.png" >

- Click "ENABLE"

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/cloud_translation_api_image.png" >

- Click "ENABLE BILLING"

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/billing_required.png" >

- Select the billing account you set up

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/select_your_billing_account.png" >

- Click "SET ACCOUNT"

## Create your API credential

- Finally, we now need to create an API credential to authenticate against this API. Click the hamburger menu in the top left > APIs and Services > Credentials

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/create_credential.png" >

- Click "CREATE CREDENTIALS" at the top and click "API Key"

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/create_api_key.png" >

- Copy this API key and put it somewhere safe. This API key is essentially your password. Click "Restrict Key" in the bottom right. As this key has power to your account, we want to make sure if it does get exposed, little harm can be done

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/api_key_created.png" >

- Name the key something meaningful to you. In the bottom left, click "RESTRICT KEY" and type "translation" in the filter. Click "Cloud Translation API". Click "SAVE"

<img src="https://github.com/dqx-translation-project/dqxclarity/blob/weblate/wiki/google_translate_api/credential_restrictions.png" >

- You are all set. With the API key you previously copied, enter that into `dqxclarity` under the Google API section and you are good to go