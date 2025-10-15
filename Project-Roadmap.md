**Add support for submission validation**

A user submit a submission as a GitHub issue. Currently, no automatic data validation is happening. For example, no check that the description is <135. A validation mechanism is needed. This implies that the bot needs to comment with possible errors into the submission issue.

**Add explanation about badges**

**Fetch data from GitHub for a submission**
If a GitHub repo is provided, some of the information can be fetched automatically
 * License
 * Description: from the repository About

**Clean submission template**
 * Update urls: github pages -> qisk.it
 * Remove "IBM maintenance status"
 * Remove markdown support for text boxes
 * Remove "Alternatives"

**Support for package repositories**
 * [PyPI](http://pypi.org/)
 * [Crate](https://crates.io/)
 * [Visual Studio | Marketplace](https://marketplace.visualstudio.com/)

**Support other-than-GitHub repositories**
 * [GitLab](https://about.gitlab.com/)
 * [Bitbucket](bitbucket.org)
 * Azure DevOps
 * [GForge](https://en.wikipedia.org/wiki/GForge)
 * [our project org](https://ourproject.org/)
 * [GNU Savannah](https://savannah.gnu.org/)
 * [SourceForge](https://sourceforge.net/)
 * Generic .git/mercurial/svn repo URL

**Enrich members data**
 * pypi downloads
 * last update date
 * open issues
 * last release