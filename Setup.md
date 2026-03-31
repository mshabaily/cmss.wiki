## CMSS Setup Instructions

This page will cover how to first install and setup CMSS on your website.

### Part One: Installation

1. To install CMSS, first open the command line in the root directory of the environment you are hosting your website in.

2. Next, you can install the software by running the following command: `git clone https://github.com/mshabaily/cmss.git .` This will install the files into the current directory.

3. Once installed, you will need to make sure you have an up-to-date version of composer installed. More information about installing composer can be found here: https://getcomposer.org/

4. Next, you can verify that composer has been installed correctly by running `composer --version`

5. Once this has been done, you can run `composer install` to install the external modules

6. After all modules are installed, you will need to verify that you have a database setup that can be used. If not, you will need to create a new database, and a database user with full access. 

You are now ready to undergo the onboarding process, instructions for which can be found here: 