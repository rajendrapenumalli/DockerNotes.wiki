
* Key aspect of volume mounts is that the write speed to a volume mount is far greater than the write speed within the container’s filesystem. 
* The reason for this is that the default container filesystem uses features such as thin provisioning and copy-on-write. 
* These features can introduce latency for write-heavy applications.
* By using a host-based volume mount, the containerized application can achieve the same write speeds as the host itself.

