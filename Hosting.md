# Hosting
On this page, we will explain how our website was hosted for Phases I and II, and then how our website is currently hosted for Phase III.


## Phases I and II - Github Pages and Namecheap

### Step 1: Create gh-pages branch
We created a branch called gh-pages. This is a special branch which publishes the GitHub Pages. Once it is published, the GitHub Pages would provide an address of the website. The domain would be the following form: https://username.github.io/repository/. 

The gh-pages branch acts as a publisher. In other words, the sources under the gh-pages branch would be reflected on the website. By the way, the master branch can also be a publisher. This can be done in the Settings tab under the section GitHub Pages.

### Step 2: Create index.html
We created the HTML file named index.html. The name is important because the GitHub Pages sets index.html as the main page of the website.

### Step 3: Create file named CNAME in order to apply a custom domain
The CNAME file (note, there is no extension) is for applying a custom domain. We obtained a custom domain from Namecheap. Then, we wrote the custom domain in the CNAME file. Our website became accessible through the custom domain.


## Phase III – Digital Ocean and Namecheap
 
### Step 1: Create Digital Ocean Droplet
First, we created an account on https://www.digitalocean.com. Since Digital Ocean doesn't offer a free service, we used a $50.00 credit from one of our educational GitHub accounts to start up our group’s Digital Ocean account. After creating our Digital Ocean account, we created a Droplet for our website. We chose the following attributes:

Image: Ubuntu 16.04.2 x64 (default) 
Size: $5/month 
Block Storage: (skip) 
Datacenter Region: New York (default) 
Additional Options: (skip) 
Add SSH keys: (skip) 
Finalize and Create: One Droplet
Droplet Name: cs329e-cartoons

Once we created our Droplet, we received an email that included our newly created IP Address.

### Step 2: Link Digital Ocean to Namecheap
After we created our Droplet, we had to go back to https://www.namecheap.com to link our domain to Digital Ocean. On our Namecheap account, we clicked on our domain, cs329e-cartoons, and then added three custom domain name servers (DNS) to it: ns1.digitalocean.com, ns2.digitalocean.com, and ns3.digitalocean.com.   After adding the new DNS, we went back to our Digital Ocean account, and we added cs329e-cartoons.me to our domain list under the Networking tab.

### Step 3: Access the website
We are now able to access our website at the following: 
1. www.cs329e-cartoons.me
2. cs329e-cartoons.me 
3. Our IP Address: http://107.170.8.240/

The IP Address was accessible immediately, but www.cs329e-cartoons.me and cs329e-cartoons.me took about forty minutes to be ready.

## Problems We Encountered

### Phases I and II
We had a problem in Step 3 for Phases I and II. When we committed the CNAME file, GitHub Pages returned a warning that our custom domain could not be applied, because the domain was already taken by another repository. We suspect this happened because Namecheap automatically created a new repository with the CNAME file. Fortunately, we were able to find the new repository, since the website showed the GitHub account. Removing the CNAME file from the auto created repository resolved this problem.

### Phase III
During Step 3 of Phase III, we encountered a problem after we linked Digital Ocean and Namecheap. Initially, only the IP address allowed us to access our website. When we loaded either www.cs329e-cartoons.me or cs329e-cartoons.me, the addresses would not load our website. We assumed Digital Ocean was just taking some time to get things set up, like the tutorial said it would. But after three days of waiting, our site was still only accessible through the IP address. At this point we decided to ask for help from the TAs, and we were told to revert back to hosting on GitHub pages, and then to try to re-add the Digital Ocean servers to Namecheap again later. So, we reverted back to hosting on GitHub pages. 

After doing that, we received an email from Digital Ocean telling us that our "Droplet [had] been compromised, [and that we'd] need to back up [our] data and transfer it to a new Droplet." Because of this, we had to create a second droplet and redo the whole Digital Ocean Tutorial. After creating our second Droplet, we re-added the servers to Namecheap. 

This second time around, our website was immediately accessible through the IP address, and it only took about forty minutes for our website to be accessible through both www.cs329e-cartoons.me and cs329e-cartoons.me.