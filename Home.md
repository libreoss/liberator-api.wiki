Welcome to the liberator wiki!

Here are some features we plan to support in the shortest time possible! :)

## Liberator REST API

Liberator provides a REST API for writing frontends. Specification is still in the design phase but here's what we have for now. [[rest-api-v1]]

Current desing docs are here: https://etherpad.mozilla.org/TNO2UUGGGf

API can be accessed on this URL: http://192.168.66.6:8080/api/v1

- [[/articles/ | articles]]
- [[/articles/:id | articles_id]]
- [[/articles/:id/content | articles_id_content]]
- [[/articles/:id/content/:id | articles_id_content_id]]

## Apps

Apps are actually different perspectives for users which will be available through the libreoss/liberator-web-frontend.

Current mockups are here, and they are still under development. 
You can find them here: https://moqups.com/hardi.nikola@gmail.com/QAcmMVau

1. [[Article Archive]]
2. [[Create New Article]]
3. [[Edit Article Content]]
4. [[Liberator Dashboard]]
5. ...

## Tools and versions
1. Django 1.7.x
2. Python 3.x
3. Vagrant 1.7.2
4. Virtualbox 4.3
5. Ansible 1.8.2

(This versions are tested and are working fine. Older may work, too... Find it out!)

## Other features and dev guidelines
1. Full automated tests (TDD) - http://www.obeythetestinggoat.com/
2. Proper i18n with .po files - https://docs.djangoproject.com/en/1.7/topics/i18n/
3. Sync with legacy dokuwiki system - https://github.com/fantastic001/pydokuwiki
4. ...