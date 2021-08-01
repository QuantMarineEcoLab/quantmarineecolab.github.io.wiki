## Team Members

[`/_members`](https://github.com/greenelab/lab-website-template/blob/main/_members)

Where your team member bios go.
Each file will automatically generate its own page according to its filename.
For example, a file with the name `tim-member.md` will generate a page at `yoursite.com/members/tim-member`.

You can also list all of your team members in one spot with the [[list component| Components#list]].

_Example:_

```markdown
---
name: Tim Member
image: images/team/some-image.jpg
role: programmer
description: Senior Programmer
aliases:
  - T Member
  - T. Member
  - Timothy Member
links:
  home-page: https://tims-website.com/
  email: tim-member@email.com
  twitter: tims_twitter
---

A bio for Tim, written in Markdown.
A descriptions of his academic studies, his recent accomplishments, his goals for the future, his likes/dislikes, etc.
One or two paragraphs is probably best.
```

**`name`**

Name to show on the team member's page.

**`image`**

Url to a portrait photo of the team member.

**`role`**

Team member's general role (e.g. "programmer", "undergrad", "phd", etc.) in your organization.

See the [[role component | Components#role]].

**`description`**

Team member's job title/position.

**`aliases`**

Team member pages have a link at the bottom that goes to the "Research" page and searches for any papers with the team member's name.
This field is a list of aliases or variations of the team member's name to search for that might be cited in papers.

**`links`**

Social media links/handles for the team member, _without_ any prefixes like `@`, `www.`, etc.