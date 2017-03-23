# Hosting
In this page, we will explain how our website is hosted through GitHub Pages.

## Github Pages
### Step 1: Create gh-pages branch
We created a branch called gh-pages. This is a special branch which publishes the [GitHub Pages](https://pages.github.com/). Once it is published, the GitHub Pages would provide an address of the website. The domain would be the following form: https://username.github.io/repository/. The gh-pages branch acts as a publisher. In other words, the sources under the gh-pages branch would be reflected on the website. By the ways, the master branch can also be a publisher. This can be done in the Setting tab under the section GitHub Pages.
### Step 2: Create index.html
We created the HTML file named index. The name is important because the GitHub Pages sets index.html as a main page of the website.
### Step 3: Create the file called CNAME in order to apply a custom domain
The CNAME file (note, there is no extension) is for applying a custom domain. We obtained a custom domain from the [Namecheap](https://www.namecheap.com/). Then, we wrote the custom domain in the CNAME file. Our website became accessible through the custom domain.
### Problem we had
We had a problem in the step 3. When we commit CNAME file, the GitHub Pages returned a warning that our custom domain could not be applied because the domain is already taken by other repository. We suspect this happened because the Namecheap automatically created new repository with CNAME file. Fortunately, we were able to find the new repository because the website showed the GitHub account. This problem was solved by removing the CNAME file in the new repository.
