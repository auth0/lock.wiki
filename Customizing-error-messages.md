You can also customize the error messages that will be displayed on certain situations:

    var widget = new Auth0Widget({
        // ... other parameters ... 
        dict: {
            loadingTitle:   'loading...',
            close:          'close',
            signin: {
                wrongEmailPasswordErrorText: 'Custom error message for invalid user/pass.',
                serverErrorText: 'There was an error processing the sign in.',
                strategyEmailInvalid: 'The email is invalid.',
                strategyDomainInvalid: 'The domain {domain} has not been setup.'
            },
            signup: {
                serverErrorText: 'There was an error processing the sign up.',
                enterpriseEmailWarningText: 'This domain {domain} has been configured for Single Sign On and you can\'t create an account. Try signing in instead.'
            },
            reset: {
                serverErrorText: 'There was an error processing the reset password.'
            }
            // wrongEmailPasswordErrorText, serverErrorText, enterpriseEmailWarningText are used only if you have a Database connection
            // strategyEmailInvalid is shown if the email is not valid
            // strategyDomainInvalid is shown if the email does not have a matching enterprise connection
        }
    });

These errors will be shown on the widget header:

![](https://i.cloudup.com/9AfFb-pbwm.png)