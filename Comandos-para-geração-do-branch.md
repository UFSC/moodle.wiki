Os comandos são:

```
git submodule add https://github.com/UFSC/moodle-local-relationship.git local/relationship
git submodule add https://github.com/UFSC/moodle-local-tutores.git local/tutores
git submodule add https://github.com/UFSC/moodle-local-report_config.git local/report_config
git submodule add https://github.com/UFSC/moodle-report-unasus.git report/unasus
git submodule add https://github.com/UFSC/moodle-webservice_soapfda.git webservice/soapfda
git submodule add https://github.com/UFSC/moodle-local-wstcc.git local/wstcc
```

https://tracker.moodle.org/secure/attachment/38392/lti-patch-moodle-2.6.patch

<pre>
cd mod/lti
git apply --stat ~/Downloads/lti-patch-moodle-2.6.patch 
git apply --check ~/Downloads/lti-patch-moodle-2.6.patch 
git apply ~/Downloads/lti-patch-moodle-2.6.patch
<pre>
