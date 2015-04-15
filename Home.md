##Welcome to the rackspace-api-cli wiki!

A dirty hack collection of _bash_ scripts developed to work with rackspace api  

######Disclaimer: _This is unofficial, created without Rackspace's official support._  

######Note: _Insert your Rackspace USERNAME & APIKEY to .cache/rs.conf_ 

######git: [https://github.com/yorin/rackspace-api-cli.git]_(https://github.com/yorin/rackspace-api-cli.git)_  

###rscloudfiles
Features:

+    Add file or directory to Rackspace cloud files
+    Extract file to Rackspace cloud files
+    Show all Rackspace link and region
+    Show generated token for whatever reason
+    Show files/directory

Example Commands

-PUT -F (content-type) (target file) (destination link)  

_(e.g., ./rscloudfile -PUT -F application/x-gzip /home/XXX.tar.gz https:\/\/rs.clouddrive.com\/v1\/MossoCloudFS_1212121\/Folder1\/)_  

-GET -F -X (target file) (target link)  

_(e.g., ./rscloudfile -F -X XXX.tar.gz https:\/\/rs.clouddrive.com\/v1\/MossoCloudFS_1212121\/Folder1\/)_  

-SHOWDRIVE  

_(e.g., ./rscloudfile -SHOWDRIVE)_  

-SHOWTOKEN  

_(e.g., ./rscloudfile -SHOWTOKEN)_  

-SHOW -F -D -X (rackspace api link)  

_(e.g., ./rscloudfile -SHOW -F -D -X https:\/\/rs.clouddrive.com\/v1\/MossoCloudFS_1212121)_  
_(e.g., ./rscloudfile -SHOW -F -D -X https:\/\/rs.clouddrive.com\/v1\/MossoCloudFS_1212121\/Folder1)_  

###rsdns
Features:  
  
+    Search DNS created  
+    Create DNS  
+    Delete DNS  
+    SHOW DNS ID  

Example Commands  

-SHOWTOKEN

_(e.g., ./rsdns -SHOWTOKEN)_  

-LISTDOMAINS"  

_(e.g., ./rsdns -LISTDOMAINS)_  

-DOMAINID (domain id)"  

_(e.g., ./rsdns -DOMAINID 3456127)_  

-DELETE (domain id)"  

_(e.g., ./rsdns -DELETE 3456127)_  

-CREATEDOM -n (domain.com) -t (ttl value)"  

_(e.g., ./rsdns -CREATEDOM -n domain.com -t 84600)_  

-CREATEREG -ty (A,CNAME) -n (domain or subdomain name) -ip (ip address) -t (ttl value) -did (domain id)"  

_(e.g., ./rsdns -CREATEREG -ty A -n domain.com -ip 127.0.0.1 -t 84600 -did 3456127)_  
