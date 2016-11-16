## Strategy

* Start off with the example policy provided with ```gradm```
* Decide what is sensitive and put that into ```$grsec_denied```
* First create the basic role layout
  * Create a ```domain``` for all regular users
  * Configure the default role with ```/ h```, ```-CAP_ALL```, ```connect disabled``` & ```bind disabled```
* Use [policy inheritance](https://en.wikibooks.org/wiki/Grsecurity/The_RBAC_System#Capability_Restrictions) as much as possible to keep the policy file small and manageable
* Restrict all [capabilities](https://en.wikibooks.org/wiki/Grsecurity/Appendix/Capability_Names_and_Descriptions) by default
* Start fixing the policy by functionality, e.g. fix login, Xorg, audio, networking, cron, suspend, bluetooth, etc...
* Double-check policy tweaks from a separate reference policy created with [full system learning](https://en.wikibooks.org/wiki/Grsecurity/The_Administration_Utility#Full_System_Learning)
* Use inheritance for those problematic subjects that call stuff from everywhere (```/usr/lib64/pm-utils/bin/pm-action``` is one example)

## Details