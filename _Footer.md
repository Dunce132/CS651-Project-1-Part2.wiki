### **1. Deployment Workflow**
<img width="1046" height="328" alt="spccommand" src="https://github.com/user-attachments/assets/602a7cb3-fee0-4f98-b8f7-347b6d97b4d3" />
To migrate the source code from the local development environment to the AWS EC2 instance, I utilized the Secure Copy Protocol (SCP). This ensured that all HTML, CSS, JavaScript, and image assets were securely transferred to the Ubuntu host.

****Note****: I transfered the directory recursively to maintain file structure for the Docker build

### **2. Containerization**
<img width="1527" height="87" alt="docker mapped to port 80" src="https://github.com/user-attachments/assets/d9a78f00-9475-4d74-b514-378ba1bb93a2" />
The application is containerized using a custom Docker image based on httpd:2.4. As shown in the status output, the container is mapping host port 80 to container port 80, allowing standard web traffic to reach the Apache server.

### **3. Static Networking (The Elastic IP)**
<img width="1137" height="667" alt="ElasticIP" src="https://github.com/user-attachments/assets/ef74f20e-3a0b-4b7d-8aef-2a9faadb29da" />
To provide a consistent entry point for users, an AWS Elastic IP was allocated and associated with the EC2 instance. This prevents the website URL from changing when the Learner Lab instance is stopped and restarted.

### **4. Public Accessibility**
<img width="1907" height="941" alt="website" src="https://github.com/user-attachments/assets/e9f37dbf-efce-46c5-be3c-9ea0bdbadb0c" />
The website is being served over the public internet via the Elastic IP. All assets, including images and Bootstrap components, are rendering correctly within the production environment.

### **5. Mobile View**
<img width="628" height="853" alt="mobile view" src="https://github.com/user-attachments/assets/16d72e0c-ac6c-4513-883e-355d55266a29" />
We used Chrome Developer Tools, and we verified the mobile responsiveness of the site. The bootstrap grid system successfully reflows the content for smaller viewports, ensuring the UI remains functional and aesthetic on mobile devices.
