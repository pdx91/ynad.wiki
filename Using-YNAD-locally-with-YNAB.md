If you are looking to try YNAD with existing credentials, please visit [YNAD](https://ynad.herokuapp.com/) and see [Using YNAB with mock data](https://github.com/pradyumna2905/ynad/wiki/Using-YNAD-with-mock-data)

If you want to try YNAB before you sign up online, you can choose to clone this repo and test it out.

Please note that you might require some familiarity with Ruby on Rails.
It also requires basic development environment set up - For e.g. postgresql, ruby 2.5.1, redis

### YNAD Setup
1. Clone the repo
    * `git clone https://github.com/pradyumna2905/ynad.git`
2. Install dependencies
    * `bundle` or `bundle install`
3. Migrate database
    * `rake db:create db:migrate`
4. _(Optional)_ Seed database
    * `rake db:seed_fu`

### Get your YNAB Access Token
1. Sign in to your [YNAB](https://www.youneedabudget.com/) account.
2. Then go to `My Account > Developer Settings > New Token`.
3. YNAB will generate a personal token for you.
4. Set this as an environment variable called `YNAB_PERSONAL_ACCESS_TOKEN`.
    * You can set up environment variables in your `~/bash_profile` OR
    * You can set it up on the fly `export YNAB_PERSONAL_ACCESS_TOKEN=xxxx`. Please note that this environment variable will only live in the current terminal window. If you want the environment variable to be persisted, use the first way.

### Using YNAD
1. Start the rails server. We will be using `foreman` since we also need to boot up sidekiq workers.
    * `foreman s`
2. Visit `localhost:5000`
3. Sign up using any credentials.
4. Once you are signed up, click **Connect YNAD** to start importing your YNAD data. Note that data is imported async via sidekiq workers and you may not see your results immediately. Please feel free to refresh the page in a bit and you should be able to see your YNAB data.

### Sending Emails in YNAD
Emails are sent out when you Add your Partner. By default, YNAD uses [Sendgrid](https://sendgrid.com/), but you can change to whatever transactional email service you prefer. Make sure to change the settings according to the provider. 
1. Once you sign up for Sendgrid and verify your account, set these environment variables.
    * `YNAD_SENDGRID_USERNAME` and `YNAD_SENDGRID_PASSWORD`
2. Sendgrid is not enabled in development mode by default, but you can enable it in `config/environments/development.rb`. Development will use `letter_opener`. That means, when an email is sent in development mode, you can view the email by going to `localhost:5000/letter_opener`.


---
If you are interested in YNAD tech stack, see [YNAD Tech Stack](https://github.com/pradyumna2905/ynad/wiki/Tech-Stack)






