# webhook: updating and creating an index

The webhook configuration is part of web/conf/resources.conf.

    webhook = {
        alma = {
                update = {
                        filename = "/data/other/datenportal/export/alma/prod/update.xml.bgzf"
                        indexname = "almaresources-staging"
                }
                basedump = {
                        filename = "/data/other/datenportal/export/alma/prod/baseline.xml.bgzf"
                        indexname = "almaresources"
                        switch = {
                                automatically = "false"
                                minDocs = "83000000"
                                minSize = "49613349376"
                        }
                }
                token = "secret"
        }
        email = "change@me"
    }

## update an index
If you want to update an index, call the webhook listener like this:

``sol@weywot2:$ curl http://localhost:7505/resources/webhook/update-alma?token=secret``

The paramter "token" must have the value configured in "webhook.alma.token".
This update call will ETl the file configured in "webhook.alma.update.filename" into the index named as described in "webhook.alma.update.indexname".


## create an index
If you want to create an index, call the webhook listener like this:

``sol@weywot2:$ curl http://localhost:7505/resources/webhook/basedump-alma?token=secret``

It's deliberately not possible to created an index not suffixed with a timestamp.
It's also deliberately not possible to assign an alias not suffixed with "-staging".
Both (suffixing timestamp to the inde-name and "-staging" to the index-alias) is done automatically.
The index-alias is created by the value found in "webhook.alma.basedump.indexname" automatically suffixing an "-staging".

## more details
Principially you can call the webhook from wherever you want, but it's not that save 
(or: transparent) as it's not guaranteed which webhook is configured or how its
configuration looks like. You would call it like this:
$ curl http://test.alma.lobid.org/resources/webhook/update-alma?token=secret
This domain is wired to the play app currently running at weywot2 at port 7505.
Note that the test-app is only running in a screen session, i.e. it is not monitored and thus not automatically restarted if down. Look at "deploy"-section on how to restart it.
Note also that you should only assign lowercased index-names, otherwise there will be problems.

## switching index aliases
We always have at least two indices and two aliases, one of them with the "-staging" suffix. This way we can always switch quickly back to an older index if there is a problem with the new one. Also, we have a stage index for testing purpose (if we don't switch the index automatically, that is).

### automatically
The switching of the aliases is done automatically if "webhook.alma.basedump.switch.automatically" is set to "true" and the values defined there ("minDocs" and "minSize") are fullfilled in the newly created index.

### manually

If you want to switch an alias from e.g. "almaresources-staging" to "almaresources", making the index productively used by https://alma.lobid.org/resources/ , you can switch the
alias manually in two ways:

#### using the elasticearch plugin "cerebro"

(see (only hbz-internally): https://dienst-wiki.hbz-nrw.de/display/SEM/Elasticsearch+Indexe?src=contextnavpagetreemode)

#### invoking the switch-alias webhook

``$ curl -Lvvv http://localhost:7505/resources/webhook/switchalias?token=secret``
If you use the webhook, be sure that the configs are ok and really deployed. See "deploy" section.
The index alias, which is to be switched,  is configured at: "webhook.alma.basedump.indexname" . This alias is switched with the same alias suffixing the "-staging".

# deploy
If you want to deploy a new morph or new programs or new configs:
It is crucial to know that it is not sufficient to reside in the git repo (sol@weywot2:[~/git/lobid-resources-test/] ) and do your normal "git pull" and "mvn clean install -DskipTests=true": you have to also restart the play app so that the new maven build and configs are taken into account. The same is true if you are going to update the "web/conf/resources.conf" - these new configs are only taken into account after a restart of the play app.
This will be made easier in the near future, see https://github.com/hbz/lobid-resources/issues/1280)).

## server
We have checkouted the git repo at three locations:

### production
The production web app (the one serving (https://alma.lobid.org/resources/) is deployed at two server, one of them is the fallback server. If the prodcution web app is failing apache, using the HA proxy, automatically switches to the fallback server when "weyowt2:7507" is down, e.g. when "weywot2:7507" is restarted when deploying. Thus we always have seemingly working API. Apache switches back to "weywot2:7507" if that one is up again. Both apps are monitored by "monit".

#### weywot2, port 7507
At "sol@weywot2:~/git/lobid-resources-alma" the production is deployed.

#### quaor1, port 7507
At "sol@quaoar1:~/git/lobid-resources-alma" the production fallback is deployed

#### test: weywot2, port 7505
To make tests not interfering with our productive API we use the repo at ``sol@weywot2:~/git/lobid-resources-test``. This is also the quick test place for aleph lobid API, thus the name is missing "alma" in its path. Don't worry, it's deliberatley so.
This serves "https://test.alma.lobid.org/resources/" (accessible only when in VPN). 
This web app is not monitored by "monit" and thus not automatically started, which is a good thing when it comes to testing. It runs in a screen session. Open it by doing: 
``solqweyowt2:~/git/lobid-resources-test/web $ screen -r`` 
We always directly see what's going on. Stop the web app by pressing "strg + c". Start it by invoking the last command ( press "strg + cursorUp") or type: 
``rm /home/sol/git/lobid-resources-test/web/target/universal/stage/RUNNING_PID; sbt "start 7505"`` 
You can see the port where it's running (7505). Detach from the screen session when it started up successfully, i.e. when you see ``[info] p.c.s.NettyServer - Listening for HTTP on /0:0:0:0:0:0:0:0:7505"``. Detaching is done by pressing "strg + a + d" (press and hold "strg" and type "ad". You should be detached and back to normal shell. Here you can exit the shell - the daemon (the web app) invoked in the screen session will not be terminated (if you would invoke the daemon in your normal shell it would be terminated if you exit the terminal).

