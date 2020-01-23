Welcome to the selenium-pom-framework documentation.

We're going to assume for this guide that you're sat on you laptop with a completely blank slate.

Initially this guide is going to be written using Mac, as that's where I am right now.  Once I've written the guide, I'll boot into Windows and add the steps you'd take for setting up your environment on Windows as well.

If you get stuck getting started with this, email you're issues over to "steve.walton@evoco.co.uk" or raise an issue here (https://github.com/digital-delivery-academy/selenium-pom-framework/issues) and tag it with "help needed") and I'll pick it up.

## Getting started

The first thing you'll need to do is create a new project in which ever IDE you use.  An IDE is a tool for writing, compiling and managing your coding projects.  It doesn't really matter which IDE you use, the most popular ones for Java are IntelliJ and Eclipse.  IntelliJ has a free Community Edition and a premium "ultimate" edition as well (which is what we use).  Eclipse is free.

### Installing your IDE

Get on Google, and find the downloads for either IntelliJ or Eclipse and get them up and running.

### Install Homebrew (Mac only)

Homebrew is a package manager for Mac, it makes it easy to install development tools and keep them up to date.

Open a Terminal window and paste the following command:

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

You may need to setup Xcodes Command Line Tools.  Follow the prompts from Homebrews console output and you'll get through it.

### Installing Java

We're going to use OpenJDK, and we're going to get version 12 as that's the version the framework currently compiles against.

Open a Terminal window and enter the following commands.

`brew tap AdoptOpenJDK/openjdk`

`brew cask install adoptopenjdk12`

`brew cask install adoptopenjdk12-jre`

### Installing Maven

Maven is what we use to resolve our dependencies and what we use to manage our build process.

Open a Terminal window and enter the following commands.

`brew install maven`

#### Creating a GitHub account

Create a GitHub account and login.  We need to generate a personal access token so we can download the framework.  Once you're logged in, visit this link https://github.com/settings/tokens and then click `Generate new token`.  Give it a name and tick the box marked `read:packages`.  You'll be shown a key, keep hold of it you need it (put it in your password manager), don't loose it because you won't be able to access it again once you've left the page and we need it in the next step.  

#### Configuring Maven

Right now, the framework comes from GitHub packages which requires some additional setup.  It's fairly straight forward though.

Open a Terminal window and enter the following commands.

`cd ~/.m2`

`mv settings.xml bkup-settings.xml`

`touch settings.xml`

`vi settings.xml`

Now, press `i` and paste the following (replacing GITHUB_USERNAME and GITHUB_PERSONAL_ACCESS_TOKEN_FOR_PACKAGES with the credentials we created in the step before): 

```
<settings xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                      http://maven.apache.org/xsd/settings-1.0.0.xsd">

    <activeProfiles>
        <activeProfile>github</activeProfile>
    </activeProfiles>

    <profiles>
        <profile>
            <id>github</id>
            <repositories>
                <repository>
                    <id>central</id>
                    <url>https://repo1.maven.org/maven2</url>
                    <releases>
                        <enabled>true</enabled>
                    </releases>
                    <snapshots>
                        <enabled>false</enabled>
                    </snapshots>
                </repository>
                <repository>
                    <id>github</id>
                    <name>GitHub OWNER Apache Maven Packages</name>
                    <url>https://maven.pkg.github.com/digital-delivery-academy/selenium-pom-framework</url>
                </repository>
            </repositories>
        </profile>
    </profiles>
    <servers>
        <server>
            <id>github</id>
            <username>GITHUB_USERNAME</username>
            <password>GITHUB_PERSONAL_ACCESS_TOKEN_FOR_PACKAGES</password>
        </server>
    </servers>
</settings>
```
Once this has been pasted, you can save and exit by pressing the `esc` key followed by typing `wq!` and then hitting the `enter` key.

### Starting a new project

We've get everything we need installed now.  All we need to do is create a new project in our IDE to get started.

Fire up whatever IDE you installed and follow its guide for creating a new project.  If you get a chance to choose, then you want to create a new `Maven` project.  With Maven projects you're usually asked to create a artifactIds and groupIds.  There's an easy format to follow:

- groupId: usually the company web address backwards without the www (googles would be com.google)
- artifactId: just the name of the project, all lower case, no spaces, words separated by dashes (like selenium-pom-framework).

Once you have a new project fired up, you should see a pom.xml in your project explorer.  Open that file up.

Now, all you have to do is add the snippet below that will download the frameworks code for you and get everything installed:

```
<dependencies>
  <dependency>
    <groupId>uk.co.evoco</groupId>
    <artifactId>selenium-pom-framework</artifactId>
    <version>0.0.4</version>
  </dependency>
</dependencies>
```
You're now ready to write tests!

Let's run over a little theory before we start coding though about the design patterns we're going to use.

### Design patterns

The project uses the Page Object Model design pattern.  This sees each page in an application modelled as an individual Java class.  These classes expose operations that could be completed within the application under test via methods in the Page Object classes.

Any method that causes the application under test to change pages, should return a new instance of the Page Object class that the application under test will end up on as a result of the action being taken by the method.

Classes in object orientated languages are a way to encapsulate pieces of functionality with other related things.  If we we're making a posh southern cup of coffee, we might have classes to represent a Cup, a Kettle, a Cafetiere, CoffeeGranuals, Milk, a Tap, and a Spoon.  The Cup class might have attributes like capacity, the type of cup (espresso cup, flat white cup, large americano cup etc).  The Kettle class might attributes like capacity and boil time.  It might also have actions like "boil", "pour" and "empty".

Actions that exist inside classes are called methods.  Methods are things that usually contain our logic.  They typically complete just one task each. Attributes hold pieces of data. Methods do things with the data.

### Writing your first test

Create a new Class in your IDE in under `src/tests/java`.  Remember, in Java, class names start with uppercase letters like this: `MyClass`.  Let's call it something like `MyFirstTest`.

You're IDE will spit our something like this:

```
public class MyFirstTest {

}
```

See the squiggily brackets?  All of our code goes in between them.  These brackets show us where blocks of logical code start and end.  It's a little note to the compiler to tell it what belongs to what.  Everything inside the brackets here will belong to the `MyFirstTest` class.

The first thing we're going to do is `extend` this class with something from the framework.  This will allow the magic to happen.

So, make your class look like this:

```
public class MyFirstTest extends BaseAbstractTest {
    
}
```

Your IDE might make the word `BaseAbstractTest` red or underlined in red or something.  That's because we need to tell the IDE and the compiler _where_ this class comes from.  So, just hover your mouse over the word and your IDE will guide you through pulling in the dependency.  Once thats done, we're good to write our first test.

```
public class MyFirstTest extends BaseAbstractTest {
    @Test
    public void testCanLoadGoogleHomepage() {
        assertThat(webDriver.getCurrentUrl(), is("https://www.google.com"));
    }
}
```

Now, there's some more importing to do to make sure the IDE and the compiler knows where some of the code we're referencing here lives.  As you did before, chuck the mouse over the red stuff and follow the guide to fix it.

There's one last component to handle before we run anything, and that is the configuration file.

#### Configuration file

The configuration file makes things happen inside the framework so you don't have to worry about them.  The most simple way of using it is putting it in the `src/test/resources` folder.  So create a new file `config.json` in this folder.

Open it up and paste the following:

```
{
  "browser": "chrome",
  "baseUrl": "https://www.google.com",
  "timeout": "30",
  "headless": false,
  "runType": "LOCAL",
}
```
Save the file.

#### Run your first test

You're good to go.  Run it.  Enjoy watching your browser dance a little.

## Next steps

Take a look at a fuller example repository here: https://github.com/digital-delivery-academy/selenium-pom-example.