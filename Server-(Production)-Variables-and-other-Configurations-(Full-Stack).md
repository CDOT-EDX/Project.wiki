# Server Configurations
Since we've had a few issues with activation e-mails and redirect links from Studio to LMS not working properly. I thought it was a good idea to put together a quick guide and checklist to track of these things and not what to change if it is needed.

There are three configuration files that control constants in the edX platform (full stack):  
1. `/edx/app/edx_ansible/server-vars.yml` (claimed by edX to overwrite all other default variables in both CMS and LMS, however this isn't always the case thus I also modify another two files)  
2. `/edx/app/edxapp/lms.env.json` (constant variables for LMS)  
3. `/edx/app/edxapp/cms.env.json` (constant variables for CMS)  

The main variables to keep in mind when checking to see if all variables are changed are:
    ### Inside `server-vars.yml`
`    EDXAPP_UNIVERSITY_EMAIL: 'jordan.anastasiade@senecacollege.ca'  `
    `EDXAPP_CONTACT_EMAIL: 'jordan.anastasiade@senecacollege.ca'  `
    `EDXAPP_DEFAULT_FEEDBACK_EMAIL: 'jordan.anastasiade@senecacollege.ca'  `
    `EDXAPP_DEFAULT_FROM_EMAIL: 'jordan.anastasiade@senecacollege.ca'  `
    `EDXAPP_DEFAULT_SERVER_EMAIL: 'jordan.anastasiade@senecacollege.ca'  `
    `EDXAPP_TECH_SUPPORT_EMAIL: 'support-edx@senecacollege.ca'  `
    `EDXAPP_BUGS_EMAIL: 'support-edx@senecacollege.ca'  `
    `EDXAPP_BULK_EMAIL_DEFAULT_FROM_EMAIL: 'no-reply@senecacollege.ca'  `
    `### Inside `lms.env.json` and `cms.env.json``
    `"CMS_BASE": "online.cdot.senecacollege.ca"    `
    `"PREVIEW_LMS_BASE": "online.cdot.senecacollege.ca"  `
    `"LMS_BASE": "online.cdot.senecacollege.ca"  `
    `"SITE_NAME": "online.cdot.senecacollege.ca"  `

If you find other defaults that need to be changed and configured or a better way to do this, feel free to add more information here.

Now all that is left is to restart the server, manually compile the assets and restart the server again.  
Refer to the **"Installing and Reinstalling Xblocks"** for steps to restart the edxapp and compiling assets located [here](https://github.com/CDOT-EDX/Project/wiki/Installing-&-Reinstalling-XBlocks-on-Production-(Full-Stack)-Server-of-edX)