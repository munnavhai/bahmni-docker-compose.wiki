# Change default password for installation variable

Default password provided as part of bahmni-installer rpm shold be changed to improve the security of the bahmni server. Full list of configurable installation variables are here, https://bahmni.atlassian.net/wiki/spaces/BAH/pages/53837974/List+Of+Configurable+Installation+Variables

New docker image build changes the default password for the following user,

OpenMRS
- admin
- reports-user

OpenELIS
- atomfeed

## Step One: 
Add password in the .env file

* bahmni_openmrs_username=admin
* bahmni_openmrs_password=
* bahmni_openelis_username=atomfeed
* bahmni_openelis_password=
* bahmni_reports_username=reports-user
* bahmni_reports_password=

### Important Note: Password for atomfeed user in OpenELIS must: be at least 7 characters, contain only upper or lower case, numbers, must have at least one of the following characters (*, $, # ,!)

## Step two: 
Change the password from the OpenMRS and OpenELIS admin panel. Restart the docker container after changing the password from admin panel.

Default password for the Bahmni sync users are configured in the following properties files,  
* OpenMRS (admin) - /opt/bahmni-lab/etc/atomfeed.properties
* OpenMRS (reports-user) - /opt/bahmni-reports/etc/bahmni-reports.properties
* OpenELIS (atomfeed) - /opt/openmrs/bahmnicore.properties