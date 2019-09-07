# new install guide

**login on fresh installed rasbian - leave everything untouched !**

run this commands **as user pi and without sudo**:  
`$ cd  `
`$ wget https://raw.githubusercontent.com/KAZOOSH/MIMR/richard-current/scripts/postinstall  `
`$ bash postinstall \<instrument name> ` 



## if everything went well:  
`$ cd ~/MIMR/scripts/  `
`$ bash deploy  `

`$ sudo update updateSystemd`


# Infos
all files will be installed in /opt/mimr

to use python or platform io you have to change you environment. 
to do so, simply run `$ source /opt/mimr/python/bin/activate  `
