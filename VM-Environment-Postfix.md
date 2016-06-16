# Postfix

There are particular pieces of our project that require the sending (optionally also to receive)  email from the server (account registration verification mainly) and in other to have this functionality we needed to have a mail transfer agent (MTA) to do so. While often referred to as a mail server, MTAs are simply one piece of the infrastructure (although MTAs usually encapsulate some of the other pieces, it perhaps better to allow for dedicated instances to handle specific responsibilities depending on the scale of your needs). To have a better idea of what comprises a mail server do read the link in the references on email infrastructure and the postfix basic setup tutorial.  

The following is a step by step process of setting up postfix with basic mail sending capability:

***Do note that the following instructions are targeted towards systems running Ubuntu but can be generally applied to systems that run some form of Linux distribution with likely minor differences in file locations and or package manager commands. The following does not go through the build process of postfix.***

1. To install postfix on Ubuntu the command is: `sudo apt install postfix`. Additionally you may want to install mailutils for mailx if you happen to not have the mail command already available on your system. The command to do so is `sudo apt install mailutils`

2. The default installation of postfix should be able to send mail at least locally on the system. In order to confirm this we can attempt to send mail from one user on the system to another. To create a new user to facilitate this test you may do the following:

    ```
    $ sudo useradd -m -s /bin/bash newUser
    $ sudo passwd newUser 
    ```

3. Once you have at least two users on the system, you can begin testing the default postfix setup. We will be doing this through the use of telnet on the localhost.

   First let use establish the connection with telnet with the localhost on port 25 which is the port for MTAs like postfix
   ```   
   $ telnet localhost 25
   ```

   On a successful connection you should see something like the following:
   ```
   Trying 127.0.0.1...
   Connected to localhost.
   Escape character is '^]'.
   220 localhost.localdomain ESMTP Postfix (Ubuntu)
   ```

   If you were unsuccessful then perhaps check if the postfix service has been started and if not start it:
   ```
   sudo postfix status
   sudo postfix start
   ```

   When you've been able to establish a connection we can now attempt to send an email locally on the system via smtp commands:
   ```
   ehlo localhost
   mail from: root@localhost
   rcpt to: newUser@localhost
   data
   Subject: My first mail on Postfix

   Hi,
   Are you there?
   regards,
   Admin
   . (Type the .[dot] in a new Line and press Enter )
   quit
   ```

   Now we can check if our newUser was able to receive the mail:
   ```
   su - newUser
   mail
   ```
   If we were successful then our mail server is in a working state albeit only capable of local mail.


## References

[Explanations of various email infrastructure pieces ](https://dev.mutt.org/trac/wiki/MailConcept)

[Postfix Official Site](http://www.postfix.org/)

[Ubuntu Community Postfix Wiki Entry](https://help.ubuntu.com/community/Postfix)

[Ubuntu Community Postfix Basic Setup Tutorial](https://help.ubuntu.com/community/PostfixBasicSetupHowto)