Welcome to the jboss7!

=> We can enable the jboss7 admin using below three commands!

   => Run the the file from bin folder called run.sh with below parameters.
      /run.sh -Djboss.as.deployment.ondemand=false


   => change the corresponding IP in the standalone.xml file in configuration folder as below.
      vim standalone.xml and the change ip address for the corresponding http tag for 8080, 9990 or 9999 port.
      we can set 0.0.0.0.


   => create the management user using add_user.sh script from bin folder. choose a as a management user.


   => Restart the jboss application.


