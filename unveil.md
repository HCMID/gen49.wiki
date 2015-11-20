# Validating your work in the UnVEIL VM

These instructions apply as of Nov., 2015.  They still require you to handle manually a few steps that future versions should automatically take care of.

## Prerequisites

1. Clone the UnVEIL VM: <https://github.com/neelsmith/unveil-vm>, and start it up (`vagrant up`).
2. In the VM, clone two repositories. Login in to the VM, open a terminal, and:

    cd /vagrant
    git clone https://github.com/neelsmith/unveil.git
    git clone https://github.com/HCMID/gen49.git


## Running the validation script

In the VM, open a terminal, and run

    sh /vagrant/gen49/scripts/dse.sh URNTOVALIDATE

Reports from UnVEIL will be in the folder `/vagrant/unveil/build`



    