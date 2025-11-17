## **Microsoft's Active Directory**
Is the backbone of the corporate world. It simplifies the management of devices and users within a corporate environment.

## **Room Objectives**
   - What Active Directory is
    -What an Active Directory Domain is
    -What components go into an Active Directory Domain
   - Forests and Domain Trust

## **Windows Domains**
 Is a group of users and computers under the administration of a given business.
 
### The main idea behind a domain is to centralise the administration of common components of a Windows 
 computer network in a single repository called Active Directory (AD)

 ### The server that runs the Active Directory services is known as a Domain Controller (DC).

 ### The main advantages of having a configured Windows domain are:

 - Centralised identity management: All users across the network can be configured from Active Directory with minimum effort.
 -  Managing security policies: You can configure security policies directly from Active Directory and apply them to users and computers across the network as needed.

   ##  **Active Directory**
   ### mongst the many objects supported by AD, we have users, groups, machines, printers, shares and many others.
   
   #### Users 
   -Users are one of the objects known as **security principals**, meaning that they can be authenticated by the
   domain and can be assigned privileges over resources like files or printers.
   -Users can be used to represent two types of entities:people,services

   #### **Machines**
   -For every computer that joins the Active Directory domain, a machine object will be created
   -Machines are also considered "security principals" and are assigned an account just as any regular user. 
   - The machine account name is the computer's name followed by a dollar sign. For example, a machine named DC2 will have a machine account called DC2$.

   #### **Security Groups**
   -Security groups are also considered security principals
   -Groups can have both users and machines as members. If needed, groups can include other groups as well.




   ## **Active Directory Users and Computers**
   To configure users, groups or machines in Active Directory, 
   we need to log in to the Domain Controller and run "Active Directory Users and Computers" from the start menu
   
