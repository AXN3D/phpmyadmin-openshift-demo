phpMyAdmin + MySQL on OpenShift CRC (Using Secrets \& ConfigMaps)



This project demonstrates how to deploy a two-tier application on OpenShift CRC using:



MySQL database server



phpMyAdmin web interface



It also covers:



Using Secrets for sensitive data



Using ConfigMaps for non-sensitive configuration



Creating internal and external services



Troubleshooting real OpenShift security issues



🧠 What You’ll Learn



Deploy MySQL with mandatory environment variables



Store database credentials in OpenShift Secrets



Store configuration values in ConfigMaps



Connect phpMyAdmin to MySQL using internal services



Expose phpMyAdmin externally using a Service / Route



Understand why containers fail on OpenShift CRC and how SCC affects them



🏗 Architecture

Browser ──> phpMyAdmin (NodePort / Route)

&nbsp;                 │

&nbsp;                 ▼

&nbsp;          MySQL (ClusterIP only)



🚨 Real Issue We Faced



The tutorial YAML worked for others but not for us on CRC.



We kept seeing:



Permission denied: make\_sock: could not bind to 0.0.0.0:80



cannot touch /etc/phpmyadmin/config.secret.inc.php



CrashLoopBackOff



ErrImagePull / ImagePullBackOff



🔍 Root Cause



Newer OpenShift CRC versions run all pods using the restricted-v2 SCC.



That means containers:



Do NOT run as root



Cannot bind to privileged ports like 80



Cannot write to system directories like /etc



The official phpMyAdmin image requires root — so it always crashes.



✅ The Fix



Grant the namespace the anyuid SCC:



oc adm policy add-scc-to-user anyuid -z default -n phpmyadmin





Restart the deployment:



oc rollout restart deployment phpmyadmin -n phpmyadmin





Now the tutorial YAML works exactly as expected.

