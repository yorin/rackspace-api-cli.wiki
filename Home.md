##Welcome to the rackspace-api-cli wiki!

A dirty hack collection of cli scripts developed to work with rackspace api

###rscloudfiles
============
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

_(e.g., ./rscloudfile -F -X XXX.tar.gz https:\/\/rs.clouddrive.com\/v1\/MossoCloudFS_1212121\/Folder1\/)  _

-SHOWDRIVE  

_(e.g., ./rscloudfile -SHOWDRIVE)  _

-SHOWTOKEN  

_(e.g., ./rscloudfile -SHOWTOKEN)  _

-SHOW -F -D -X (rackspace api link)  

_(e.g., ./rscloudfile -SHOW -F -D -X https:\/\/rs.clouddrive.com\/v1\/MossoCloudFS_1212121)  _
_(e.g., ./rscloudfile -SHOW -F -D -X https:\/\/rs.clouddrive.com\/v1\/MossoCloudFS_1212121\/Folder1)  _
