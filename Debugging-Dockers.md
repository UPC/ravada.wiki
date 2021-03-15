If you want to debug rvd_back launch in dockers do it this way.

# Install Ravada Docker

Install Ravada Dockers the usual way [[https://ravada.readthedocs.io/en/latest/docs/INSTALLfromDockers.html]]

# Disable supervisord

Launch a bash shell in ravada back and disable supervisord to restart rvd_back

    docker exec -it ravada-back bash
    root@aaa9068c0b51:/ravada# apt update
    root@aaa9068c0b51:/ravada# apt install vim
    root@aaa9068c0b51:/ravada# vim /etc/supervisord.conf

Set this line from true to false

    autorestart=false



