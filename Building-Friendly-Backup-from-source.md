    git clone git@github.com:wurp/Friendly-Backup.git
    git clone git@github.com:wurp/Friendly-Backup-lib.git
    git clone git@github.com:wurp/Friendly-Backup-integration-test.git
    git clone git@github.com:wurp/Friendly-Backup-server.git
    
    # This step can be skipped, since the package will be downloaded from geekcommune.com
    pushd Friendly-Backup-lib
    ./mvn-install-missing-jars.sh
    mvn package
    popd
    
    pushd Friendly-Backup
    mvn package
    
    # To be continued...
