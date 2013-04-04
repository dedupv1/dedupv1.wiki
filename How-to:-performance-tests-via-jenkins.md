In jobs overview of jenkins, switch to tab "dedup-systests". There choose one of the templates, prefixed with "template" and create a new job copying it. Replace the prefix "template" with an abbrevation of the branch to be tested by this new job (e.g. "chr-next" or "dmeister-i398").<br />
<br />
In test parameters, specify the email address where notifications will be send to. You might change the dedupv1 configuration file used for this test, but it have to exists in the currently used dedup-systest branch in the directory "conf/test/". At additional_params, set the option "--build#branch" to the branch to be tested and choose one or more of the default test patterns defined below, separated by comma.<br />
<br />
You might leave the rest as it is and save the new job.<br />
<br />
Then start the new Job optionally adapting the parameters.<br />
<br />
After the job ended, the performance summary can be viewed in artifacts ("result.json")
