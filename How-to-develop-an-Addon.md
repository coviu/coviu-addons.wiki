# Step 1: Decide URL of your new Addon
The address of Addon can be public or local. We suggest you assign a public URL to your Addon (e.g. https://{your domain}/addon.js) so you can collaborate on development. With this, you can quickly develop and host Addons to adapt to business needs.

If you don’t want a domain to host your Addon, you can choose a local url (e.g. http://localhost:3000/addon.js)

# Step 2: Request development environment access and config
Request access at the [Parter Service Desk](https://coviu.atlassian.net/servicedesk/customer/portal/8) and make sure to include your Addon URL from Step 1.

We will create your account in Coviu's development environment, and attach the Addon with URL you provided. In the development environment, you can easily set up a call and try out all related functions as you are an administrator in the team account by default. This registers you on our development environment, so please be aware it is subject to regular changes.

In **Settings --> Config --> Addons** you will see Addon already installed in your account. When you launch a call window, you can easily load and activate your Addon in the drawer on the right-hand side. 

In **Settings --> Billing & Payment** please add Stripe's test credentials into the payment section, to ensure that your development environment account does not expire: Visa: 4242 4242 4242 4242 and any combination of Expiry and CVC.

# Step 3: Build your Addon based on sample code
Check sample code in this repo for simple viewer Addons and other examples, which give you:
* Boilerplate of code structure
* How the API works
* Where to put your main business logic
* Basic setting of webpack, allowing you to build your Addon immediately

# Step 4: (Local development only) Config local DNS
_If you choose local URL for your Addon, you can ignore this step._

To realise local development for each engineer in your team, we suggest redirecting Addon URL to Addon file launched in local machine. In other words, you need to tell your local DNS that the Addon is not public, but from your local. That means you can run Coviu's development environment, but load your local Addon.

To configure your local DNS server, please follow:
* In MacOS: https://markinns.com/archive/how-to-setup-a-local-dns-host-file-on-mac-os-x.html
* In Windows: https://blog.kowalczyk.info/article/10c/local-dns-modifications-on-windows-etchosts-equivalent.html

# Step 5: Enter Coviu’s software development life cycle
Once you finish software development, you can enter the full software development life cycle (SDLC) on Coviu. Please submit your source code at the [Parter Service Desk](https://coviu.atlassian.net/servicedesk/customer/portal/8) to get your source code reviewed. 

Once code is approved, we will build and host your Addon file in our staging environment to let you process User Acceptance Testing (UAT). Then you can choose whether to release to production environment or re-submit another version of source code to continue iterating.
