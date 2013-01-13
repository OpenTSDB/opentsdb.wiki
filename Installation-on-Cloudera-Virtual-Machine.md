This is a quick guide for installing on Clouderas pre-built Hadoop-machines.

First, download and install a Cloudera Demo VM (I fetched a copy of [CDH4](https://ccp.cloudera.com/display/SUPPORT/Cloudera%27s+Hadoop+Demo+VM+for+CDH4).)

Once you got that up and running with networking, enter the following in a terminal:

    sudo yum install git automake gnuplot
    git clone https://github.com/OpenTSDB/opentsdb.git
    cd opentsdb
    ./build.sh
    env COMPRESSION=none HBASE_HOME=/usr/lib/hbase ./src/create_table.sh
    mkdir /tmp/tsd

Finally, start TSD with:

    ./build/tsdb tsd --port=4242 --staticroot=build/staticroot/ --cachedir=/tmp/tsd/

You should now be able to play with OpenTSDB on `http://<virtual machine ip>:4242`.