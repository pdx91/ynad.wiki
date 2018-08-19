# Known Bugs

1. When your partner gets and invitation to join YNAD, there is a link 'Accept Invitation'. That link redirects to the YNAD sign up page, with a param `code` - something in the form `ynad.herokuapp.com?code=xxxx`. If that code is lost in redirect, the `friendship` does not establish. 😢 