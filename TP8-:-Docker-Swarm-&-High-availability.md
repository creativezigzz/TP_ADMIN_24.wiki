2. Mise en place de votre Swarm

Une fois l'initialisation faite, docker nous renvoi un token qu'il faut ensuite mettre dans les autres VPS


user@vpsthibs:~/.docker$ docker service create --name web -p 8080:80 --replicas 2 thibdel/imgswarm:1.0
ijoar7s273b4l8zp8jb2ynq22
overall progress: 2 out of 2 tasks
1/2: running   [==================================================>]
2/2: running   [==================================================>]
verify: Service ijoar7s273b4l8zp8jb2ynq22 converged

Si un des VPS crash (ou autre) l'autre VPS prend le relais et devient le Leader des managers.