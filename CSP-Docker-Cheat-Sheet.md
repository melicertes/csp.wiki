| Docker Stats |
|:-------------|
| `docker stats --all --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"` |

| Update Installer |
|:-------------|
| `curl -o cspinstaller.jar -# http://central.env.domain/repo-loads/vm/upd/conf-client-cspapp-0.4.0-SNAPSHOT.jar` |

| Clear the machine for a fresh installation |
|:-------------|
| `docker kill $(docker ps -q)`<br>`docker rm $(docker ps -aq)`<br>`docker system prune`<br>`cd /opt/cspinst/`<br>`rm .clientconf.*`<br>`kill $(ps aux \| grep java \| head -1\| awk '{print $1}')`<br><br>\# Giannis' notes for cleaning CSP<br>``docker kill `docker ps -q` ``<br>``docker rm `docker ps -a -q` ``<br>`docker system prune`<br>`cd /root/`<br>`rm *.conf`<br>`rm *.env`<br>`ls -la`<br>`cd /opt/csp/modules/`<br>`ls -la`<br>`rm -rf * .`<br>`ls -la`<br>`rm .state*`<br>`cd /opt/csp/modules/`<br>`cd ../../cspinst/`<br>`ls`<br>`ls -la`<br>`rm .clientconf.*`<br>`ls -la`<br>`ps aux \| grep java`<br>`rm /tmp/spring.log && kill -9 23393`<br>``docker image rm `docker image ls -a -q` `` |

| Repair MISP after update of a module |
|:-------------|
| `docker-compose kill`<br>`docker-compose rm -f`<br>`docker volume rm MISPAdapterDatavolume MISPDatavolume MYSQLDatavolume MISPSharedDatavolume`<br>`sh first-time.sh`<br>`docker-compose up -d` | 

