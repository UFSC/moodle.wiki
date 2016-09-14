Os comandos são:

```
git submodule add https://github.com/UFSC/moodle-local-relationship.git local/relationship
git submodule add https://github.com/UFSC/moodle-local-tutores.git local/tutores
git submodule add https://github.com/UFSC/moodle-local-report_config.git local/report_config
git submodule add https://github.com/UFSC/moodle-report-unasus.git report/unasus
git submodule add https://github.com/UFSC/moodle-webservice_soapfda.git webservice/soapfda
git submodule add https://github.com/UFSC/moodle-local-wstcc.git local/wstcc
```

Moodle issue: [MDL-40761](https://tracker.moodle.org/browse/MDL-40761) - LTI Consumer should send more user roles

<pre>
cd mod/lti
wget https://tracker.moodle.org/secure/attachment/50718/lti-patch-moodle-3.0.patch 
git apply --stat lti-patch-moodle-3.0.patch.1
git apply --check lti-patch-moodle-3.0.patch.1
git apply lti-patch-moodle-3.0.patch.1
rm lti-patch-moodle-3.0.patch.1
<pre>
