# Next steps following setting up a developing environment 

## Set up a test cluster
1. Run the vstart script:
`RGW=0 MDS=0 ../src/vstart.sh --debug --new -x --localhost --bluestore --without-dashboard` 

2. Check cluster health. This is like the "home Page" of the cluster:
`./bin/ceph -s`

##  Create a ceph pool
1. Create a new pool where you will store your object  
`./bin/ceph osd pool create my-pool`
2. Check that the pool exists
`./bin/ceph osd pool ls`

## Upload a file as an object to that pool
1. Create a text file 
`echo "Hello, world!" > hello-world.txt`
2. Upload the text file to the pool. Here, we us the rados command to upload the file as an object into the pool. This command uploads hello-world.txt to pool "my-pool" as the object "my-object"
`./bin/rados put my-object --pool=my-pool hello-world.txt`

## List and Retrieve objects in the pool
1. List the objects currently stored in the pool:
`./bin/rados ls --pool=my-pool`
2. Retrieve the object's contents, saving it to a new text file:
`./bin/rados get my-object --pool=my-pool retrieved-hello-world.txt`
3. Verify the new files contents 
`cat retrieved-hello-world.txt`