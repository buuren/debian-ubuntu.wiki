http://christophermaier.name/blog/2010/09/01/host-only-networking-with-virtualbox

1) Create a virtual network interface in host virtualbox

2) shutdown guest. Go to network settings. Adapter1: NAT, adapter2: host only (choose the interface from point 1)

3) Start and Login to guest.