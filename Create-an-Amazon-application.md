* Go to [https://developer.amazon.com](https://developer.amazon.com) and sign in with your Amazon account.
* Click **Apps & Services** and select **Alexa** from the menu
* Choose **Alexa Skills Kit** and add a new skill, call it **Hello Plugin**, and fill in the form:
  * For **Skill Type**, choose _Custom Interaction Model_
  * For **Invocation name**, use a short phrase of your choice such as _My Application_
  * On the **Interaction Model** tab:
    * put in **Intent Schema** from this file: sample_intents.json
    * put in **Sample Utterances** from this file: sample_utterances.txt
  * On the **Configuration** tab:
    * put in _https://your.site/alexa/endpoint_ as your **Endpoint**
    * choose _No_ for **Account linking**
  * On the **SSL Certificate** tab, choose what kind of SSL certificate is your site using
* Save the configuration
* Write down the _Application ID_ back on the original **Skill information** screen