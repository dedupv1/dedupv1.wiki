Copy /usr/bin/sysbench from another ubuntu system to the dedup machine.  

Run sysbench on the related drive with the following command:  

    sysbench --test=fileio --max-time=3200 --file-block-size=2K --file-io-mode=sync --file-extra-flags=sync --file-fsync-freq=0 --file-total-size=64G --max-requests=1000000 --file-test-mode=rndwr --num-threads=16 --init-rng=on cleanup
    sysbench --test=fileio --max-time=3200 --file-block-size=2K --file-io-mode=sync --file-extra-flags=sync --file-fsync-freq=0 --file-total-size=64G --max-requests=1000000 --file-test-mode=rndwr --num-threads=16 --init-rng=on prepare
    echo "3" > /proc/sys/vm/drop_caches # Drops all caches
    sysbench --test=fileio --max-time=3200 --file-block-size=2K --file-io-mode=sync --file-extra-flags=sync --file-fsync-freq=0 --file-total-size=64G --max-requests=1000000 --file-test-mode=rndwr --num-threads=16 --init-rng=on run

Optional: Monitor the io-stats periodically with iostat:  
    `iostat -d -k -p sda -x -t 5`
