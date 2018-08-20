# Known Issues

1. When your partner gets and invitation to join YNAD, there is a link 'Accept Invitation'. That link redirects to the YNAD sign up page, with a param `code` - something in the form `ynad.herokuapp.com?code=xxxx`. If that code is lost in redirect, the `friendship` will not be established. 😢

2. When importing transactions in YNAD, it will check if a transaction with the same `ynad_id` exists. In other words, YNAD will not duplicate transactions. Although, there are cases when transactions are duplicated. Exact cause unknown, but might have something to do with recurring/scheduled transactions. 🤢 

3. When you sign in, there's a flash message - "You are already signed in." What? 😕 