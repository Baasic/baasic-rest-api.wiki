
### Core

* [GET] (root-get)

* **lookups**
  * [GET] (lookup-get)

* **versions**
  * [GET] (version-get-applications)

* **system-versions**
  * [GET] (version-get)

* **applications**
  * [DELETE] (applications-delete)
  * [GET] (applications-get)
  * [PUT] (applications-put)
  * **activate**
    * [PUT] (applications-put-activate)
  * **deactivate**
    * [PUT] (applications-put-deactivate)



### Media Vault

* **media**
  * **vault**
    * **streams**
	  * [GET] (mediavaultstream-get)
	  * [POST] (mediavaultstream-post)
	  * [PUT] (mediavaultstream-put)
    * **preprocessing-settings**
	  * [GET] (mediavaultpreprocessingprovidersetting-get)
	  * [GET (By Search Criteria)] (mediavaultpreprocessingprovidersetting-get-by-search-criteria)
	  * [PUT] (mediavaultpreprocessingprovidersetting-put)
    * **settings**
	  * [GET] (mediavaultsetting-get)
	  * [PUT] (mediavaultsetting-put)
  * **vaults**
    * [DELETE] (mediavault-delete)
    * [GET] (mediavault-get)
    * [GET (By Search Criteria)] (mediavault-get-by-search-criteria)
    * [PUT] (mediavault-put)
    * **batch**
	  * [DELETE] (mediavault-delete-batch)
	  * [PUT] (mediavault-put-batch)



### Files

* **file-streams**
  * [GET] (filestream-get)
  * [POST] (filestream-post)
  * [PUT] (filestream-put)

* **files**
  * [DELETE] (file-delete)
  * [GET] (file-get)
  * [GET (By Search Criteria)] (file-get-by-search-criteria)
  * [PUT] (file-put)
  * **batch**
    * [DELETE] (file-delete-batch)
    * [PUT] (file-put-batch)
    * **link**
	  * [POST] (file-post-link-batch)
  * **acl**
    * [GET] (file-acl-get)
    * [PUT] (file-acl-put)
    * **actions**
      * **roles**
	    * [DELETE] (file-acl-delete-by-role)
      * **users**
	    * [DELETE] (file-acl-delete-by-user)



### Membership

* **login**
  * [DELETE] (login-delete)
  * [GET] (login-get)
  * [POST] (login-post)
  * [PUT] (login-put)
  * **social**
    * [GET] (social-login-get)
    * [POST] (social-login-post)

* **permissions**
  * [POST] (permissions-post)
  * **sections**
    * [GET] (permissions-get-by-search-criteria)
    * **actions**
      * **roles**
	    * [DELETE] (permissions-delete-by-role)
      * **users**
	    * [DELETE] (permissions-delete-by-username)
  * **actions**
    * [GET] (permissions-get-accessaction)
    * [GET (By Search String)] (permissions-get-accessaction-by-search-string)

* **lookups-roles**
  * [DELETE] (role-delete)
  * [GET (By Search Criteria)] (role-get-by-search-criteria)
  * [GET] (role-get)
  * [POST] (role-post)
  * [PUT] (role-put)

* **recover-password**
  * [POST] (recover-password-post)
  * [PUT] (recover-password-put)

* **users**
  * [DELETE] (user-delete)
  * [GET] (user-get)
  * [GET (By Search Criteria)] (user-get-by-search-criteria)
  * [POST] (user-post)
  * [PUT] (user-put-update)
  * **approve**
    * [PUT] (user-put-approve)
  * **disapprove**
    * [PUT] (user-put-disapprove)
  * **social-login**
    * [DELETE] (user-delete-social-login)
    * [GET] (user-get-social-login)
  * **lock**
    * [PUT] (user-put-lock)
  * **unlock**
    * [PUT] (user-put-unlock)
  * **change-password**
    * [PUT] (user-put-update-password)
  * **exists**
    * [GET] (user-get-checkusername)

* **register**
  * [POST] (register-post)
  * **activate**
    * [PUT] (register-put)



### Key Value Module

* **key-values**
  * [DELETE] (keyvalue-delete)
  * [GET (By Search Criteria)] (keyvalue-get-by-search-criteria)
  * [GET] (keyvalue-get)
  * [POST] (keyvalue-post)
  * [PUT] (keyvalue-put)



### Value Set Module

* **value-sets**
  * [DELETE] (valueset-delete)
  * [GET (By Search Criteria)] (valueset-get-by-search-criteria)
  * [GET] (valueset-get)
  * [POST] (valueset-post)
  * [PUT] (valueset-put)
  * **items**
    * [DELETE] (valueset-items-delete)
    * [GET (By Search Criteria)] (valueset-items-get-by-search-criteria)
    * [GET] (valueset-items-get)
    * [POST] (valueset-items-post)
    * [PUT] (valueset-items-put)



### Article Module

* **article**
  * **comments**
    * [DELETE] (article-comments-delete)
    * [GET] (article-comments-get)
    * [GET (By Search Criteria)] (article-comments-get-by-search-criteria)
    * [POST] (article-comments-post)
    * [PUT] (article-comments-put)
    * **approve**
	  * [PUT] (article-comments-approve)
    * **flag**
	  * [PUT] (article-comments-flag)
    * **spam**
	  * [PUT] (article-comments-spam)
    * **report**
	  * [PUT] (article-comments-report)
    * **unapprove**
	  * [PUT] (article-comments-unapprove)
    * **unflag**
	  * [PUT] (article-comments-unflag)
    * **unspam**
	  * [PUT] (article-comments-unspam)
    * **unreport**
	  * [PUT] (article-comments-unreport)
  * **settings**
    * [GET] (article-settings-get)
    * [PUT] (article-settings-put)
  * **ratings**
    * [DELETE] (article-rating-delete)
    * [GET (By Search Criteria)] (article-rating-get-by-search-criteria)
    * [GET] (article-rating-get)
    * [GET (By User)] (article-rating-get-by-user)
    * [POST] (article-rating-post)
    * [PUT] (article-rating-put)
  * **subscribers**
    * [GET] (article-subscriber-replies-get)
    * [GET (By Search Criteria)] (article-subscriber-get-by-search-criteria)
  * **comment-replies**
    * [DELETE] (article-comment-replies-delete)
    * [GET] (article-comment-replies-get)
    * [GET (By Search Criteria)] (article-comment-replies-get-by-search-criteria)
    * [POST] (article-comment-replies-post)
    * [PUT] (article-comment-replies-put)
    * **approve**
	  * [PUT] (article-comment-replies-approve)
    * **flag**
	  * [PUT] (article-comment-replies-flag)
    * **spam**
	  * [PUT] (article-comment-replies-spam)
    * **report**
	  * [PUT] (article-comment-replies-report)
    * **unapprove**
	  * [PUT] (article-comment-replies-unapprove)
    * **unflag**
	  * [PUT] (article-comment-replies-unflag)
    * **unspam**
	  * [PUT] (article-comment-replies-unspam)
    * **unreport**
	  * [PUT] (article-comment-replies-unreport)
  * **tags**
    * [DELETE] (article-tag-delete)
    * [GET] (article-tag-get)
    * [GET (By Search Criteria)] (article-tag-get-by-search-criteria)
    * [POST] (article-tag-post)
    * [PUT] (article-tag-put)

* **articles**
  * [DELETE] (article-delete)
  * [GET (By Search Criteria)] (article-get-by-search-criteria)
  * [GET] (article-get)
  * [POST] (article-post)
  * [PUT] (article-put)
  * **comments**
    * [DELETE] (articlecomments-delete)
    * [DELETE (All)] (articlecomments-delete-by-article)
    * [GET] (articlecomments-get)
    * [GET (By Search Criteria)] (articlecomments-get-by-article-search-criteria)
    * [POST] (articlecomments-post)
    * [PUT] (articlecomments-put)
    * **replies**
	  * [DELETE] (articlecomment-replies-delete)
	  * [DELETE (All)] (articlecomment-replies-delete-by-article-comment)
	  * [GET (By Search Criteria)] (articlecomment-replies-get-by-article-comment-search-criteria)
	  * [GET] (articlecomment-replies-get)
	  * [POST] (articlecomment-replies-post)
	  * [PUT] (articlecomment-replies-put)
      * **approve**
	    * [PUT] (articlecomment-replies-approve)
      * **flag**
	    * [PUT] (articlecomment-replies-flag)
      * **spam**
	    * [PUT] (articlecomment-replies-spam)
      * **report**
	    * [PUT] (articlecomment-replies-report)
      * **unapprove**
	    * [PUT] (articlecomment-replies-unapprove)
      * **unflag**
	    * [PUT] (articlecomment-replies-unflag)
      * **unspam**
	    * [PUT] (articlecomment-replies-unspam)
      * **unreport**
	    * [PUT] (articlecomment-replies-unreport)
    * **approve**
	  * [PUT] (articlecomments-approve)
    * **flag**
	  * [PUT] (articlecomments-flag)
    * **spam**
	  * [PUT] (articlecomments-spam)
    * **report**
	  * [PUT] (articlecomments-report)
    * **unapprove**
	  * [PUT] (articlecomments-unapprove)
    * **unflag**
	  * [PUT] (articlecomments-unflag)
    * **unspam**
	  * [PUT] (unarticlecomments-spam)
    * **unreport**
	  * [PUT] (articlecomments-unreport)
  * **acl**
    * [GET] (article-acl-get)
    * [PUT] (article-acl-put)
    * **actions**
      * **roles**
	    * [DELETE] (article-acl-delete-by-role)
      * **users**
	    * [DELETE] (article-acl-delete-by-user)
  * **archive**
    * [PUT] (article-put-archive)
  * **publish**
    * [PUT] (article-put-publish)
  * **purge**
    * [DELETE] (article-delete-all)
  * **restore**
    * [PUT] (article-put-restore)
  * **unpublish**
    * [PUT] (article-put-unpublish)
  * **ratings**
    * [DELETE] (articlerating-delete)
    * [DELETE (All)] (articlerating-delete-by-article)
    * [GET] (articlerating-get)
    * [GET (By Search Criteria)] (articlerating-get-by-article-search-criteria)
    * [POST] (articlerating-post)
    * [PUT] (articlerating-put)
  * **users-ratings**
    * [GET] (articlerating-get-by-article-user)
  * **tags**
    * [DELETE (All)] (article-tag-delete-by-article-all)
    * [DELETE] (article-tag-delete-by-article)
    * [GET] (article-tag-get-by-article)
    * [GET (By Search Criteria)] (article-tag-get-by-article-search-criteria)
    * [POST (Tag)] (article-tag-post-by-article-tag)
    * [POST] (article-tag-post-by-article-entry)



### Dynamic Resources Module

* **resources**
  * [DELETE] (resource-delete)
  * [GET (By Search Criteria)] (resource-get-by-search-criteria)
  * [GET] (resource-get)
  * [PATCH] (resource-patch)
  * [POST] (resource-post)
  * [PUT] (resource-put)
  * **acl**
    * [GET] (resource-acl-get)
    * [PUT] (resource-acl-put)
    * **actions**
      * **roles**
	    * [DELETE] (resource-acl-delete-by-role)
      * **users**
	    * [DELETE] (resource-acl-delete-by-user)

* **schemas**
  * [DELETE] (schema-delete)
  * [GET] (schema-get)
  * [GET (By Search Criteria)] (schema-get-by-search-criteria)
  * [POST] (schema-post-insert)
  * [PUT] (schema-put)
  * **generate**
    * [POST] (schema-post-generate)



### Subscription System

* **subscriptions**
  * [GET] (subscription-get-whole-channel)
  * [GET (Part)] (subscription-get-channel-part)
  * [POST] (subscription-post-whole-channel)
  * [POST (Part)] (subscription-post-channel-part)
  * [DELETE] (subscription-delete-whole-channel)
  * [DELETE (Part)] (subscription-delete-channel-part)
  * **users**
    * [GET] (subscription-get-whole-channel-user)
    * [GET (Part)] (subscription-get-channel-part-user)
    * [POST] (subscription-post-whole-channel-user)
    * [POST (Part)] (subscription-post-channel-part-user)
    * [DELETE] (subscription-delete-whole-channel-user)
    * [DELETE (Part)] (subscription-delete-channel-part-user)



### User Profile Module

* **profiles**
  * [DELETE] (profile-delete)
  * [GET (By Search Criteria)] (profile-get-by-search-criteria)
  * [GET] (profile-get)
  * [POST] (profile-post)
  * [PUT] (profile-put)
  * **acl**
    * [GET] (profile-acl-get)
    * [PUT] (profile-acl-put)
    * **actions**
      * **roles**
	    * [DELETE] (profile-acl-delete-by-role)
      * **users**
	    * [DELETE] (profile-acl-delete-by-user)
  * **work**
    * [DELETE] (work-delete)
    * [GET] (work-get)
    * [GET (By Search Criteria)] (work-get-by-search-criteria)
    * [POST] (work-post)
    * [PUT] (work-put)
  * **skills**
    * [DELETE] (userskill-delete)
    * [GET] (userskill-get)
    * [GET (By Search Criteria)] (userskill-get-by-search-criteria)
    * [POST] (userskill-post)
    * [PUT] (userskill-put)
  * **educations**
    * [DELETE] (education-delete)
    * [GET] (education-get)
    * [GET (By Search Criteria)] (education-get-by-search-criteria)
    * [POST] (education-post)
    * [PUT] (education-put)

* **profile-lookups-skills**
  * [DELETE] (skill-delete)
  * [GET] (skill-get)
  * [GET (By Search Criteria)] (skill-get-by-search-criteria)
  * [POST] (skill-post)
  * [PUT] (skill-put)
  * **batch**
    * [DELETE] (skill-delete-batch)
    * [POST] (skill-post-batch)
    * [PUT] (skill-put-batch)

* **lookups**
  * **organizations**
    * [DELETE] (organization-delete)
    * [GET] (organization-get)
    * [GET (By Search Criteria)] (organization-get-by-search-criteria)
    * [POST] (organization-post)
    * [PUT] (organization-put)
    * **batch**
	  * [DELETE] (organization-delete-batch)
	  * [POST] (organization-post-batch)
	  * [PUT] (organization-put-batch)
  * **companies**
    * [DELETE] (company-delete)
    * [GET] (company-get)
    * [GET (By Search Criteria)] (company-get-by-search-criteria)
    * [POST] (company-post)
    * [PUT] (company-put)
    * **batch**
	  * [DELETE] (company-delete-batch)
	  * [POST] (company-post-batch)
	  * [PUT] (company-put-batch)


