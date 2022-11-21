## Setting up project using IntelliJ IDEA
### Cloning project
1. Open IntelliJ IDEA
2. Create new project from GIT repository
* If no project is opened, then
Select "Projects" and then "Get from VCS"

![New Project from Welcome screen](https://github.com/AccTABootcamp/selenium_java_basic/blob/master/img/setup/new_project_get_from_vcs.png)

* If existing project is opened, then
Select "File" -> "New" -> "Project from Version Control..."

![New Project from Development screen](https://github.com/AccTABootcamp/selenium_java_basic/blob/master/img/setup/new_project_get_from_vcs_2.png)

3. Set "URL" and "Directory" for the project
* Use `https://github.com/AccTABootcamp/selenium_java_basic` for "URL"
![Getting project clone link](https://github.com/AccTABootcamp/selenium_java_basic/blob/master/img/setup/git_project_from_vcs.png)
![Creating project from Git repo](https://github.com/AccTABootcamp/selenium_java_basic/blob/master/img/setup/git_project_from_vcs.png)

4. Select "Clone"
* Select how to open project if asked - "This Window" or "New Window" (presence of this pop-up is controlled by user settings)

### Setting up Java and libraries
1. Select "File" -> "Project Structure..."

![Open Project Structure](https://github.com/AccTABootcamp/selenium_java_basic/blob/master/img/setup/open_project_structure.png)

2. Set Project SDK to Java 1.8 and Project language level to 8

![Project Structure](https://github.com/AccTABootcamp/selenium_java_basic/blob/master/img/setup/project_structure_java.png)

### Update Webdrivers
1. Go to [Install browser drivers](https://www.selenium.dev/documentation/webdriver/getting_started/install_drivers/)
2. Select Browser (e.g. Chromium/Chrome)
3. From the opened page select version that matches your OS and browser version
4. After download has completed, extract executable from the archive and copy to projects `/lib` directory (overwrite existing file if needed)