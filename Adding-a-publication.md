Each paper published by a member of the team should be included on the Publications tab of the website. Only the DOI, an image, and a publication pdf are needed to post a publication. The details about the publication are generated automatically. 

With the `_data` folder there is a file named `sources.yaml`. Here you will find information on each publication. This information automatically generates the `citations.yaml` file which population the Publications page of the website. 


_Example:_

```markdown

- id: 10.1111/oik.07770
  image: https://quantmarineecolab.github.io/images/journal_covers/2020_White_etal_Oikos.png
  extra-links:
    - type: pdf
      link: pdfs/2020_White_etal_Oikos.pdf
    - type: source
      link: https://github.com/eastonwhite/MPA-disturbances
      text: Code
  tags:
    - monitoring
    - marine protected areas
    - fisheries
    - spatial ecology

```


**`name`**

Name to show on the team member's page.

**`image`**