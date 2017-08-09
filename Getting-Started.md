# Accounts

Ask for/request/create account in the following order:

1. EKP account: ask EKP admins. The [EKP Twiki](http://www-ekp.physik.uni-karlsruhe.de/twiki/bin/view/Main/WebHome) provides useful information about many many topics new students are confronted with in their first days at the EKP (ask colleagues for common username/password).  
1. [CERN registration](http://www-ekp.physik.uni-karlsruhe.de/twiki/bin/view/EkpCms/FirstCERNVisit) or
   CERN official [webpage](http://usersoffice.web.cern.ch/new-registration)  
1. [Grid certificate](http://www-ekp.physik.uni-karlsruhe.de/twiki/bin/view/EkpCms/GridCert) or 
   GridKa [webpage](https://gridka-ca.kit.edu/)  
1. [NAF@DESY account](http://www-ekp.physik.uni-karlsruhe.de/twiki/bin/view/EkpCms/NAFatDESY) or 
   NAF official [webpage](https://naf-wiki.desy.de/GettingANafAccount)  

It makes life easier if you try/insist on getting the same username everywhere.

**Note**: In case you cannot access the KIT twiki (e.g. RWTH Aachen newcomers), see below for instructions.

Further accounts needed:

- [GitHub account](https://github.com/). Try to get a [Student Developer Pack](https://education.github.com/) with additional features for free.
- You might need a [Skype](http://www.skype.com) account.

#### EKP account 

Follow the instructions at [EKP Trac server](https://ekptrac.physik.uni-karlsruhe.de/) under the section _Requesting user accounts_.

#### CERN account

* Ask an authorized person to initiate the registration process for you.
* Contact the IT-Service Desk via e-mail (it.servicedesk@cern.ch) and ask for a login-name and a temporary password (you might have to send a copy of your passport or personal ID again).
* Change password immediately and pass the [Computer Security Course](http://www.cern.ch/account).
* Contact CMS Computing via e-mail (cms.computing@cern.ch) and ask them to add your account to the _zh_ group as well as the egroup _cms-web-access_ to be able to access certain TWiki/Indico pages.

#### CMS registration

* IMPORTANT: You can register at CERN only if you have a valid CERN contract
* Fill out registration form at [iCMS](http://cms.cern.ch/iCMS/jsp/secr/reg/reg.jsp) and send a copy of your passport or personal ID.
* In case the above link does not work send an e-mail to the cms.people(AT)cern.ch. They will send you new links to fill the registration form and to upload a copy of your personal ID or passport. (Safari does not work properly to fill the registration form!)
* or follow these steps:

In order to get registered into CMS:

STEP 1:
Upload a copy (scan) of your passport or official identification document, using the link
(the link is secure as it is using https)
(use enough scan resolution in order to get it readable by the secretariat)
https://cms.cern.ch/ident/scanUpload.cgi?scan_key=SOM44Z88XS

STEP 2:
Fill in the registration form, using the link
http://cms.cern.ch/iCMS/admin/newregistration?key=SOM44Z88XS

The form will then be forwarded (for acknowledgement) to the team leader of your institute.

(PLEASE NOTE THAT THOSE TWO LINKS SHOULD ONLY BE USED BY THE SAME PERSON.)

* Wait for approval by your team leader or your deputy team leader.

#### Grid certificate

* Apply for a Grid-Ca certificate [here](https://gridka-ca.kit.edu/).
* As soon as you receive your certificate, look through the following pages for exporting your certificate as well as converting it:
** [Export](https://gridka-ca-sec.fzk.de/help/zertifikate_exportieren.php)
** [Convert](https://gridka-ca-sec.fzk.de/help/zertifikate_und_schluessel_konvertieren.php)
* Create a directory called `.globus` in your home directory and move the `user-cert.pem` and `userkey.pem`(exactly this names!) in there and set the rights as follows:
```bash
chmod 400 userkey.pem
chmod 644 usercert.pem
```

#### VO registration

In order to be able to submit jobs to the grid, you need to become a member of the CMS Virtual Organisation (VO). Following the [TWiki page](https://twiki.cern.ch/twiki/bin/viewauth/CMS/GermanUsersComputingSupportGerman), this should be no problem. For simplicity, you might want to use the same e-mail address you were using for getting your gridka-ca.

If you completed all the steps for converting your certificate, the command `voms-proxy-
init -voms cms -debug -verify` should work and you are now able to use the grid.

#### NAF@DESY account

If you don't have a DESY account
* Follow the instruction at [NAF](http://it.desy.de/services/computing_infrastructure/national_analysis_facility___naf/index_eng.html) under the section _Member of another German university or institute?_.
* Fill the form and submit the request. 
* Once you receive the email of the activation of your account, change the password (command `passwd`).

If you have already had a DESY account
* Send your user name at DESY and your previous group to naf-helpdesk(AT)desy.de by specifying your new group(CMS) and stating that you would like to move your account to af-cms namespace.
* You can also keep your access to your previous group, if you need. Explain the situation in your e-mail.

For more information, see [CMS TWiki Page](https://twiki.cern.ch/twiki/bin/viewauth/CMS/HamburgWikiComputingNAF) (you will need to have a CERN account for this).



# Mailing Lists and Other Communication

Request to be subscribed to the following mailing lists:

- artus@lists.kit.edu: ask PhD students. Forum for general/technical discussions about the Kappa and Artus frameworks.
- kit-higgs@lists.kit.edu: ask PhD students. Forum for discussions related to the Higgs analysis.
- cms-htautau-work@cern.ch: ask Roger. H->tautau working group at CERN
- cms-tau-desy-kit@desy.de: ask Roger. German H->tautau working group
- ekp-hh-l@lists.kit.edu/ekp-hh@lists.kit.edu: ask PhD students if not automatically subscribed. General EKP discussions
- ekp-quastis@lists.kit.edu: ask PhD students. Read by group of Prof. Quast.
- cms-tau-AC3B@cern.ch (for Aachen people): go to https://e-groups.cern.ch/e-groups/EgroupsSearchForm.do, search for "cms-tau-AC3B" and subscribe for it.

To get subscribed to the mailing lists hosted at KIT send a mail with the subject `subscribe LISTNAME YOUR NAME` to sympa@lists.kit.edu. The listname in always the first part of the corresponding email address (before the `@`). Sending these emails will notify the list-admins of your request and they will act accordingly. You will get a confirmation of you subscription as soon as it is accepted.

Additionally, you might consider subscribing yourself to relevant topics of [CERN Hypernews](https://hypernews.cern.ch/HyperNews/CMS/SECURED/central-subscribe.pl) after you obtained a CERN account and after you created a separate Hypernews account.

Thunderbird is a useful mail client, that also supports filtering/moving mails into dedicated sub-directories according to keywords/addresses.


## Chat

Your EKP account comes along with a jabber account (`<username>@ekpjabber.physik.uni-karlsruhe.de`). Connect to it with existing jabber clients (e.g. Pidgin). The EKP jabber provides a contact list of all EKP members and therefore makes communication between colleagues very easy.

Since the CERN jabber is discontinued, the main communication channel is a Skype chat. Although we agreed on sending information that nobody should miss via mail, it is recommended to be always connected to this chat during working hours to simplify discussions within the group. Join it [here](https://join.skype.com/fbOnnrfclrRe).


# Commit Rights

Ask PhD students for commit rights in the following repositories by telling them your GitHub username.

- [Artus](https://github.com/artus-analysis/Artus)
- [KITHiggsToTauTau](https://github.com/cms-analysis/HiggsAnalysis-KITHiggsToTauTau)
- [Kappa](https://github.com/KappaAnalysis/Kappa)
- [KappaTools](https://github.com/KappaAnalysis/KappaTools)

Make sure, that you **watch** all of these repositories on GitHub.
