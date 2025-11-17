## **Microsoft's Active Directory**
It is the backbone of the corporate world. It simplifies the management of devices and users within a corporate environment.

## **Room Objectives**
   - What Active Directory is
    -What is an Active Directory Domain?
    -What components go into an Active Directory Domain
   - Forests and Domain Trust

## **Windows Domains**
- It is a group of users and computers under the administration of a given business.
 
- The main idea behind a domain is to centralise the administration of common components of a Windows 
 computer network in a single repository called Active Directory (AD)

- The server that runs the Active Directory services is known as a Domain Controller (DC).

 ### The main advantages of having a configured Windows domain are:

 - Centralised identity management: All users across the network can be configured from Active Directory with minimum effort.
 -  Managing security policies: You can configure security policies directly from Active Directory and apply them to users and computers across the network as needed.

   ##  **Active Directory**
   ### mongst the many objects supported by AD, we have users, groups, machines, printers, shares, and many others.
   
   #### Users 
   -Users are one of the objects known as **security principals**, meaning that they can be authenticated by the
   domain and can be assigned privileges over resources like files or printers.
   -Users can be used to represent two types of entities: people, services

   #### **Machines**
   -For every computer that joins the Active Directory domain, a machine object will be created
   -Machines are also considered "security principals" and are assigned an account just as any regular user. 
   - The machine account name is the computer's name followed by a dollar sign. For example, a machine named DC2 will have a machine account called DC2$.

   #### **Security Groups**
   -Security groups are also considered security principals
   -Groups can have both users and machines as members. If needed, groups can include other groups as well.




   ## **Active Directory Users and Computers**
   To configure users, groups, or machines in Active Directory, 
   We need to log in to the Domain Controller and run "Active Directory Users and Computers" from the Start menu.


   ## **These containers are created by Windows automatically and contain the following:**

   - Built-in: Contains default groups available to any Windows host.
    -Computers: Any machine joining the network will be put here by default. You can move them if needed.
    -Domain Controllers: Default OU that contains the DCs in your network.
    -Users: Default users and groups that apply to a domain-wide context.
    -Managed Service Accounts: Holds accounts used by services in your Windows domain.


## **Authentication Methods**
/-When using Windows domains, all credentials are stored in the Domain Controllers.   
-Whenever a user tries to authenticate to a service using domain credentials,
the service will need to ask the Domain Controller to verify if they are correct. 
-Two protocols can be used for network authentication in Windows domains:

*Kerberos: Used by any recent version of Windows. This is the default protocol in any recent domain.
*NetNTLM: Legacy authentication protocol kept for compatibility purposes.

### Kerberos Authentication
-Kerberos authentication is the default authentication protocol for any recent version of Windows.
-Users who log into a service using Kerberos will be assigned tickets. 
-Users with tickets can present them to a service to demonstrate they have already authenticated into the network before and are therefore enabled to use it.


### When Kerberos is used for authentication, the following process happens:
1-The user sends their username and a timestamp encrypted using a key derived from their password to the Key Distribution Center (KDC), a service usually installed on the Domain Controller in charge of creating Kerberos tickets on the network.
-The KDC will create and send back a Ticket Granting Ticket (TGT)
-Notice the TGT is encrypted using the krbtgt account's password hash, and therefore, the user can't access its contents. 

2. When a user wants to connect to a service on the network, like a share, website, or database, they will use their TGT to ask the KDC for a Ticket Granting Service (TGS). TGS are tickets that allow connection only to the specific service they were created for.
-To request a TGS, the user will send their username and a timestamp encrypted using the Session Key, along with the TGT and a Service Principal Name (SPN), which indicates the service and server name we intend to access.
-The KDC will send us a TGS along with a Service Session Key, which we will need to authenticate to the service we want to access.
- The TGS is encrypted using a key derived from the Service Owner Hash.
-The Service Owner is the user or machine account that the service runs under.
-The TGS contains a copy of the Service Session Key in its encrypted contents so that the Service Owner can access it by decrypting the TGS.

3. The TGS can then be sent to the desired service to authenticate and establish a connection. The service will use its configured account's password hash to decrypt the TGS and validate the Service Session Key.


### **NetNTLM Authentication**
NetNTLM works using a challenge-response mechanism.

1. The client sends an authentication request to the server they want to access.
2. The server generates a random number and sends it as a challenge to the client.
3. The client combines their NTLM password hash with the challenge (and other known data) to generate a response to the challenge and sends it back to the server for verification.
4. The server forwards the challenge and the response to the Domain Controller for verification.
5. The domain controller uses the challenge to recalculate the response and compares it to the original response sent by the client. If they both match, the client is authenticated; otherwise, access is denied. The authentication result is sent back to the server.
6 . The server forwards the authentication result to the client.

Note that the user's password (or hash) is never transmitted through the network for security.

