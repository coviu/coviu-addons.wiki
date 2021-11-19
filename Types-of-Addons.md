Now that you've decided an App fits your product, the next step is to consider the best method of implementation.

## Native App
If you have the capacity to build web applications, then you can create an App specifically for Coviu. Using the code in this repo, you can see how the Apps work. Feel free to use this code to create your own, and reach out to us for technical support via the Service Desk.

Example Native App: [Pearson WISC-V](https://coviu.com/addons/coviu-pearson-wiscv-plugin) and [ResAppDx](https://coviu.com/addons/external-resapp-plugin)

Pro: 
* Ultimate flexility in the Apps user experience and capability
* Ability to interact with your APIs (once registered via webhooks)

Con: 
* Invest the technical capacity to build a complete App for Coviu's platform
* Thorough technical review required for deployment on Coviu

## IFrame App
Apps can also be created be rendering an IFrame into the Addon window. This method can work well if you have an existing website which is suitable for rendering. Through the IFrame, its possible to show the host (usually clinician) and guest (usually client/patient) different views. It's also possible to allow both the guest and host to interact with an existing website.

Example of IFrame Addon: [eLr for Coviu](https://coviu.com/addons/coviu-elr-resource-plugin)

Pro: 
* Use an existing website, or easily create a new one

Con: 
* User interactions are limited to point/click/type 
* Inherent limitations of an IFrame




