This is a Knowledge base of snippets and shortcut to help your work as a Unity Developer (git, confluence and internal Unity tools)

## Useful links
- [Okta](https://unity.okta.com/app/UserHome)
- [Unity Internal Doc](https://internaldocs.unity.com/)
- [Service Desk](https://jira.unity3d.com/plugins/servlet/desk)

## Git

### Worktree
In base repo folder:
  - `git worktree add ../path-to-new-worktree trunk`

- To list all commits directly one the branch ( not coming from merge ) since <hash> the git command line is :
  - `git log --oneline --no-merges --first-parent <hash>..HEAD`

Very useful for listing commits since last trunk PR.

### Branching workflow

- To rebase and force push:
  - `git rebase -i origin/base-branch`
  - `git push origin <your_branch_name> -f`

- If you merge trunk in a branch and someone else pushes to it before you merge, you need to:
  - `git fetch -p`
  - `git merge <LATEST-COMMIT-SHA>`
  - `git commit -m "Merge latest changes"`
  - `git push`

- `git pull --rebase <remote>`
- `git checkout -b <branch>`
- `git merge <branch>`

### Rebasing
Rebasing on hierarchy/develop
- `git pull --rebase origin hierarchy/develop`
- Fix all conflicts
- `git push --force` # You need to force push to force rewriting commit history

### Various Diff
- Diff against local branch: `git difftool -d -b <branch name>`
- Diff file: `git diff branch1:file branch2:file`

### Stash
- `git stash` : Put current changes in your working directory into stash for later use. 
- `git stash pop`: Apply stored stash content into working directory, and clear stash.

### Resolve a conflict
- `git mergetool <filename>`

### Reset/Undo:

- Discard changes in working directory. This operation is unrecoverable. : `git checkout -- [file]`
- Reset staging area to match most recent commit, but leave the working directory unchanged. `git reset`
- Reset staging area and working directory to match most recent commit and overwrites all changes in the working directory: `git reset --hard`
- Resets both the staging area & working directory to match. Deletes uncommitted changes, and all commits after <commit>. : `git reset --hard <commit>`


### Clean and purge a repo:
- `git clean -dffx`

### Patch
`<any diff expression> > ../patches/patchfile.patch`

Generate a patch

- Apply a Patch: `git apply --reject patch_file.patch` (--reject will apply as mush as possible even if some part fail)
- If patch file is properly formatted `git am -3 <patch file>`
- Fork has a nice Apply patch functionality. Not sure if it keeps conflict markers.

Generate a path from a PR:

- Just add `.patch` or `.diff` to the github PR
- Example: `https://github.cds.internal.unity3d.com/unity/unity/pull/24030.diff`

## Squash all commits of a branch
Assuming `origin/feature_branch` is your feature branch and you want to squash it against `trunk`
- `git reset --soft trunk`
- `git add .`
- `git commit -m "squash it baby!"`

from [stackoverflow](https://stackoverflow.com/questions/25356810/git-how-to-squash-all-commits-on-branch)
### Good Git cheatsheet
- [50 commands you should know](https://www.freecodecamp.org/news/git-cheat-sheet/)
- [Cheat sheet Poster](https://doabledanny.gumroad.com/l/git-commands-cheat-sheet-pdf)
- [Bigger and better cheatsheet](https://about.gitlab.com/images/press/git-cheat-sheet.pdf)

### Find unity version containing a specific commit
- Use [Merge Vision](https://mergevision.ds.unity3d.com/) 
- This internal doc [article](https://internaldocs.unity.com/editor_and_runtime_development_guide/DevelopmentProcess/merge-vision/merge-vision/) gives more info on this process.

## Build unity

- Build Debug with
    - `je`
- Build Release with
    - `jer`
- Build visual studio solution with
    - `jp`
- If building solutions gives errors, try
    - `./jam ProjectFiles -sUSE_JAM_BACKEND=1`
- Open visual studio solution with
    - `de`
- To build the Standalone player
    - `./jam WinPlayer -sCONFIG=debug|release`
- To build the bugreporter
    - `./jam bugreporter -sCONFIG=debug|release`
- To build old versions of Unity
    - `./jam Editor* -sCONFIG=debug|release  (*Editor or WinEditor)`

## Launching Unity
- Open the Unity hub
    - `unity`
- Open unity with a project
    - `unity -projectpath path/to/project`
- Open unity with a new project
    - `unity -createproject path/to/new/project`
- Open unity with a new project from a template
    - `unity -createproject path/to/new/project -cloneFromTemplate path/to/templat
- Open unity with a new project and no UPM cache
    - `UPM_NPM_CACHE_PATH=D:/Temp/npm UPM_CACHE_PATH=D:/Temp/upm unity -createproject path/to/new/project`
- Launch a dev Unity build like a build from the Hub
    - `D:\travail\unity\hub-installs\2022.1.0a12\Editor\Unity.exe -projectpath D:/travail/unity/projects/fogbugz/case-1367675 -useHub -hubIPC -cloudEnvironment production -hubSessionId YOUR_SESSION_ID -accessToken YOUR_ACCESS_TOKEN`
- With UTR:
```
run.bat --projectpath Modules/QuickSearch/Tests/QuickSearch
run.bat --projectpath ../code/UniLisp/projects/UniLispExamples
run.bat --projectpath ../Projects\UnityProjectsTemplates\DragonCrashers
```


## Run Unity Tests
- In Batch mode like Katana
    - `unity -projectPath "C:\Work\tests\NewSceneTemplate_2020" -batchmode -testPlatform editmode -forgetProjectPath -automated "-forceFullStacktrace Assert" -api-profile NET_Standard_2_0 -runTests -automated -accept-apiupdate`
- With UTR:
    - `perl utr.pl --suite=editor --fail-on-assert --generate-test-projects=verified --testproject=com.unity.quicksearch --zero-tests-are-ok=1 --testfilter=Unity.QuickSearch.QuickSearchToolTests.Search_SceneObjects(1)`
    - `perl utr.pl --suite=editor --fail-on-assert --zero-tests-are-ok=1 --testproject=Modules/QuickSearch/Tests/QuickSearch --clean-library`
     -` perl utr.pl --suite=editor --fail-on-assert --zero-tests-are-ok=1 --testproject=Tests/EditModeAndPlayModeTests/GraphToolsFoundation --clean-library`
- With UTR like Yamato
    - Need qs_run_test project (found on Seb's google drive)
    - Modify manifest.json accordingly.
    - Copy this function into batch_profile:
    ```
    function utr() {
        array=( "${@}" )
        title 'testing...'
        pd="$(dirname "$1")"
        test_name="$(basename "$1")"
        pl='./artifacts/projectlist.txt'
        echo "$pd" > $pl
        perl utr.pl --suite=editor --projectlist=$pl --open-report --testproject=$test_name ${array[@]:1}
        local RETVAL=$?
        if [ $RETVAL -ne 0 ] ; then
            error "TEST $test_name"
            return $RETVAL
        else
            update_title
        fi
    }
    ```

    - `utr ../tests/qs_run_tests --clean-library`

    - `utr ../tests/qs_run_tests --clean-library --testfilter=TransactionManagerTests --editor-location="D:\travail\unity\hub-installs\2020.2.0a18\Editor"`
    
- PureCSharpTests: `perl utr.pl --suite=integration --testfilter=ExpressionEvaluatorTests`

- Run ApiUpdater tests: `perl utr.pl --suite=ApiUpdater`

- Run Native tests: `perl utr.pl --fail-on-assert --suite=NativeEditor`

- Some useful parameters for utr:
    - `--reruncount=VALUE`     The maximum number of times to re-run failed tests to discover
      instabilities, Default value: 0
    
    - `--repeat=VALUE`         Repeat test execution n times, Default value: 0
      
    - `--replay-path=VALUE`    Replays test session from specified path

- Some useful parameters when running Unity:
  - `-createproject`
  - `-cleanTestPrefs`


Useful test args: `--testproject=Modules/QuickSearch/Tests/QuickSearch --repeat=1`

- `perl utr.pl --suite=editor --testproject=Modules/QuickSearch/Tests/QuickSearch --open-report  -cleanTestPrefs --testfilter=SceneProviderTests`
- `perl utr.pl --suite=editor --testproject=Tests/EditModeAndPlayModeTests/SceneTemplate`
- `perl utr.pl --suite=editor --testproject=Tests/EditModeAndPlayModeTests/EditorModes`
- `perl utr.pl --suite=editor --testproject=Tests/EditModeAndPlayModeTests/InspectorWindow`
- `perl utr.pl --suite=editor --testproject=Tests/EditModeAndPlayModeTests/ShortcutManagerInit`
- `perl utr.pl --suite=editor --testproject=Hierarchy`


- To attach and debug to a test running with UTR, you have two choices:
    - Add this line where you want to break:
      `System.Diagnostics.Debugger.Launch();`

    Sometimes it doesn't work. You can also add the folowing parameter to utr:
    - `--debug`

## Native tests
To run the native tests:
- `./run test native HierarchyCore`
- `./run test native Hierarchy`

In order to debug native tests you can:
- Compile Unity in debug
- run the following Unity command:
- `perl utr.pl --suite=native --testfilter=HierarchyCore --debug`
- This will allow you to attach your debugger to the process and you can put break point in your native tests.

You can also start unity using Visual Studio and specify the following switch:
- `-runNativeTests HierarchyCore`
![image](https://github.com/lochrist/DocHoliday/assets/6123812/ab5ceac9-eaa8-4577-b2ae-29fdf63510f2)




## Integration Tests
**No satisfying solution for now...**

Some information [here](https://internaldocs.unity.com/automation/TestFrameworks/IntegrationTests/RunningTests/)

Run with Visual Studio

1) You need Visual Studio with Resharper installed
2) Run jam ManagedProjectFiles from the command line.
3)  Open the generated Projects/CSharp/Unity.CSharpProjects.gen.sln solution.
4) Open a test .cs file.
5) Resharper will display a bubble next to each test, click it to run.

Manual method:
1) Run the test from utr. Found the artifacts path:
![image](https://user-images.githubusercontent.com/6123812/203405544-3992cfa1-f326-4211-8a81-9913d79920bd.png)

2) This folder should contain Artifacts explaining where the generated projects have been put on disk:
![image](https://user-images.githubusercontent.com/6123812/203406198-5ddd9d9d-3de5-4e5c-b4b9-8e6eb2e6b06e.png)

4) Open the RawLog and look for the command line arguments passed to Unity:
![image](https://user-images.githubusercontent.com/6123812/203406412-fbcf544a-37fc-4cb8-ad42-6fbfeba884ef.png)


5) Go to the generated folder and open it with Unity:
![image](https://user-images.githubusercontent.com/6123812/203405888-903750c1-4ee7-4b20-944f-2715f3ea6167.png)


## Dots Development
- #dots-monorepo -> Where everything happens and where the current version of Unity is specified.

![image](https://user-images.githubusercontent.com/6123812/198095325-bc414b06-130f-4c31-a3c2-8ffc7fb429fe.png)

- Dots [repo](https://github.cds.internal.unity3d.com/unity/dots)

## Testcases template
```cs
public class QueryEngineTestCase
{
   public string query;

   public QueryEngineTestCase(string query)
   {
       this.query = query;
   }

   public override string ToString()
   {
       return query;
   }
}

public class QueryEngineTests
{
    public static IEnumerable<QueryEngineTestCase> GetQueryEngineTestCase()
    {
        yield return new QueryEngineTestCase("c=Boid") {};
    }

    [Test]
    public void ConvertToHierarchySearch([ValueSource(nameof(GetQueryEngineTestCase))] QueryEngineTestCase test)
    {

    }
}
```

## Documentation Generation
- For trunk itself, documentation is done in the *.xml files. To generate documentation, use the project:
    - `unity -projectpath Tools/DocTools/UnityDocBrowser/`

    You must open the prject twice after a build. Open the menu Window->Internal->Doc Browser
- To validate the documentation, go into Tools/DocTools, then run
    - `perl ./verify.pl`

- To generate the documentation, go into Tools/DocTools, then run
    - `perl ./run.pl`

- To generate the documentation for one file, go into Tools/DocTools, then run
    - `perl ./run.pl --onefile Search.QueryEngine_1`

    This is essentially generating the html for the documentation in the namespace "Search" for the class "QueryEngine". It is the name of the member in the xml file.

- To run the tests of the APIDocGenerator:
    - Add this line where you want to break:
      `System.Diagnostics.Debugger.Launch();`      
    - `./jam DocGen`
    - `./jam DocGenTests`
    - `perl utr.pl --suite=docmodel`

## Package documentation
- Install the Package Doc Manager: https://github.cds.internal.unity3d.com/unity/com.unity.package-manager-doctools
  - Installing using URL in the package manager didn't work. I had to download the package and link to it.
- More [info](https://confluence.unity3d.com/display/DOCS/Package+Manager+Doc+Tools) on package documentation.
- Open Package manager, select the package in your project you want to validate. See that there is a new Validate button
![image](https://user-images.githubusercontent.com/6123812/228250022-61e24c01-e241-4832-bb8c-1637d5c24684.png)
- Press Validate and View Results.


## Unity preferences
Registry: Computer\HKEY_CURRENT_USER\SOFTWARE\Unity Technologies\Unity Editor 5.x

![Registry](https://user-images.githubusercontent.com/6123812/226606083-0a8149d9-b4da-40ab-96f5-595974c864e5.png)


## Entrian setup
```
e:\UnitySrc\gunity1\Editor
e:\UnitySrc\gunity1\Runtime
e:\UnitySrc\gunity1\Modules
e:\UnitySrc\gunity1\Tests
e:\UnitySrc\gunity1\Projects\Jam
```
## Resharper giving you errors in C++?
- Flush the caches: `C:\Users\sebastien.phaneuf\AppData\Local\JetBrains\Transient\ReSharperPlatformVs15\v191_278f5cf5\SolutionCaches`
 
## Code coverage
`perl utr.pl --suite=editor --testproject=Modules/QuickSearch/Tests/QuickSearch/ --enable-code-coverage --coverage-results-path="cov-path" --coverage-options="generateAdditionalMetrics;generateHtmlReport;assemblyFilters:+UnityEditor.QuickSearchModule"`

## Unity Downloader CLI
The Unity downloader cli allows you to make a build of a branch on katana and download the build.
- `unity-downloader-cli -u editor/tech/search-window-uitk -c editor`

## Bokken
If using git, you might have to add the existing ssh key to git
- `ssh -i /path/to/key`

## Managing PRs
- My PRs in [Unity/unity](https://github.cds.internal.unity3d.com/unity/unity/pulls/sebastienp).
- My Pr in [Dots](https://github.cds.internal.unity3d.com/unity/dots/pulls/sebastienp).

Validating PR state:
- [Evergreen](https://evergreen.ds.unity3d.com/). Look at the bottom of the page:

![image](https://user-images.githubusercontent.com/6123812/198035062-8b7170c5-de10-4404-8b76-6a1a208fea47.png)

- Evergreen on [trunk](https://evergreen.ds.unity3d.com/unity/trunk/queue)

## Yamato commands
All PR commands can be seen [here](https://internaldocs.unity.com/editor_and_runtime_development_guide/DevelopmentProcess/pr-process/pr-commands/?utm_source=github&utm_medium=pr-body&utm_campaign=shipyard).

## Yamato Builders
- 21.3 : guess work. 
   --testproject=Modules/QuickSearch/Tests/QuickSearch (Test EditorTests - WindowsEditor - Part 4 of 4, remainder)
- 22.3 : guess work. 
   --testproject=Modules/QuickSearch/Tests/QuickSearch (Test EditorTests - WindowsEditor - Part 4 of 4, remainder)
- 23.2 (see Tests/Sharding)
   - --testproject=Modules/QuickSearch/Tests/AttributeValidation (Test EditorTests - WindowsEditor - Part 7 of 10)
   - --testproject=Modules/QuickSearch/Tests/QuickSearch (Test EditorTests - WindowsEditor - Part 4 of 10)
   - --testproject=Modules/QuickSearch/Tests/SearchExamples (Test EditorTests - WindowsEditor - Part 6 of 10)
- 23.2 Mac 11.5 (see Tests/Sharding)
   - --testproject=Modules/QuickSearch/Tests/AttributeValidation (Test EditorTests - MacEditor (macOS 11.5) - Part 4 of 10)
   - --testproject=Modules/QuickSearch/Tests/QuickSearch (Test EditorTests - MacEditor (macOS 11.5) - Part 9 of 10)
   - --testproject=Modules/QuickSearch/Tests/SearchExamples (Test EditorTests - MacEditor (macOS 11.5) - Part 5 of 10)
- 23.3 Windows (see Tests/Sharding)
   - --testproject=Modules/QuickSearch/Tests/AttributeValidation (Test EditorTests - WindowsEditor - Part 6 of 10)
   - --testproject=Modules/QuickSearch/Tests/QuickSearch (Test EditorTests - WindowsEditor - Part 9 of 10)
   - --testproject=Modules/QuickSearch/Tests/SearchExamples (Test EditorTests - WindowsEditor - Part 4 of 10)
- 23.3 Mac 11.5 (see Tests/Sharding)
   - --testproject=Modules/QuickSearch/Tests/AttributeValidation (Test EditorTests - MacEditor (macOS 11.5) - Part 3 of 10)
   - --testproject=Modules/QuickSearch/Tests/QuickSearch (Test EditorTests - MacEditor (macOS 11.5) - Part 1 of 10)
   - --testproject=Modules/QuickSearch/Tests/SearchExamples (Test EditorTests - MacEditor (macOS 11.5) - Part 2 of 10)
- Neutron: we need to run the UXEngineering builder. See [AreaGroup Builders](https://internaldocs.unity.com/version/neutron/main/development_process/ci/area-jobs/) for more information.

For Trunk, The QuickSearch Project uses these builder for all platforms:

- Test EditorTests - WindowsEditor - x64 - Part 9 of 10
- Test EditorTests - WindowsEditor - Arm64 - Part 9 of 10
- Test EditorTests - LinuxEditor - x64 - Part 8 of 10
- Test EditorTests - MacEditor - Arm64 - (VM) - Part 1 of 10
- Test EditorTests - MacEditor - x64 - Part 1 of 10

For trunk The SceneTemplate project uses these builder for all platform:
Tests/EditModeAndPlayModeTests/SceneTemplate:

- Test EditorTests - WindowsEditor - x64 - Part 9 of 10
- Test EditorTests - WindowsEditor - x64 - (DebugAllocator) - Part 9 of 10
- Test EditorTests - WindowsEditor - x64 - (Coverage) - Part 9 of 10
- Test EditorTests - WindowsEditor - Arm64 - Part 9 of 10
- Test EditorTests - MacEditor - x64 - (Debug) - Part 7 of 10
- Test EditorTests - MacEditor - x64 - (DebugAllocator) - Part 7 of 10
- Test EditorTests - MacEditor - Arm64 - (VM) - Part 7 of 10
- Test EditorTests - MacEditor - x64 - Part 7 of 10
- Test EditorTests - MacEditor - x64 - (Device) - Part 7 of 10

For trunk The Settings project uses these builder for all platform:
Tests/EditModeAndPlayModeTests/Settings:

- Test EditorTests - WindowsEditor - x64 - Part 2 of 10
- Test EditorTests - WindowsEditor - x64 - (DebugAllocator) - Part 2 of 10
- Test EditorTests - WindowsEditor - x64 - (Coverage) - Part 2 of 10
- Test EditorTests - WindowsEditor - Arm64 - Part 2 of 10
- Test EditorTests - MacEditor - x64 - (Debug) - Part 3 of 10
- Test EditorTests - MacEditor - x64 - (DebugAllocator) - Part 3 of 10
- Test EditorTests - MacEditor - Arm64 - (VM) - Part 3 of 10
- Test EditorTests - MacEditor - x64 - Part 3 of 10
- Test EditorTests - MacEditor - x64 - (Device) - Part 3 of 10

## Yamato Hierarchy Builders In Neutron
The file `<Neutron>\Tests\EditModeAndPlayModeTestsProjectListToAreaMap.md` stores a mapping between Test project and which Area builder will run it:

`| Tests/EditModeAndPlayModeTests/Hierarchy | UX Engineering |`

Then you need to find the proper builder on Yamato:

![image](https://github.com/user-attachments/assets/897b5a86-4553-422b-8292-a1c436a2533f)


For Hierarchy you can use the following builder configuration:

- Unity7 Win 10 ([QV] Test EditorTests - WindowsEditor (CoreCLR - Win10) [UX Engineering])
    - --testproject=Tests/EditModeAndPlayModeTests/Hierarchy

## Yamato Woes
- [Yamato for Katana Users](https://confluence.unity3d.com/pages/viewpage.action?spaceKey=ES&title=Yamato+FAQ+for+Katana+Users)
- Rerun: run the job **as is**, at the commit it was initially run.
![image](https://user-images.githubusercontent.com/6123812/198035782-5b846716-46f7-4c66-a620-62f470ae7c9b.png)
- If you want to know which builder runs which project check [here](https://raw.github.cds.internal.unity3d.com/unity/unity/trunk/Tests/Sharding/EditorTests_ProjectToShardMap.md?token=GHSAT0AAAAAAAAAOLK74VSZ4PTPRCUW54O6ZHE2HUQ)

QuickSearch builder is in **Test EditorTests - WindowsEditor - Part 4 of 10**

![image](https://user-images.githubusercontent.com/6123812/235154907-ee842813-20ca-41f0-a3c9-11fb00d0cef3.png)


- Queue job: run a specific job with all the new commits that have been pushed.
![image](https://user-images.githubusercontent.com/6123812/198036002-a4b22ec6-a7e9-4fe3-8317-70d3e6a4bbe7.png)

- To run a job with specific utr command line arguments. Click the Edit Variables in the Queue job dialog and add arguments to **Bisection**:

![image](https://user-images.githubusercontent.com/6123812/198036406-d5dd740e-91c9-47f5-b020-2ba4d0f492ac.png)

- To find the **TestRunnerLog.json**. Go to `Artifacts -> build-ReportedArtifacts@build/build/ReportedArtifacts

![image](https://user-images.githubusercontent.com/6123812/198036873-8bdb9780-26fa-44d1-ab8d-3dfa4e68e138.png)

## Publishing/Promoting QuickSearch
- Quicksearch on [yamato](https://unity-ci.cds.internal.unity3d.com/project/145)
- QuickSearch on [github](https://github.cds.internal.unity3d.com/unity/com.unity.quicksearch)
- [How to release package](https://confluence.unity3d.com/pages/viewpage.action?spaceKey=RM&title=How-to%3A+Release+Packages)
- More info on [package promotion](https://github.cds.internal.unity3d.com/unity/rm-package-promotion/tree/master/promotions)

Steps to get the package ready for Package Manager:
1. [Publish](https://unity-ci.cds.internal.unity3d.com/project/145/branch/master/jobDefinition/.yamato%2Fpromotion.yml%23publish)
2. [Promote](https://unity-ci.cds.internal.unity3d.com/project/145/branch/master/jobDefinition/.yamato%2Fpromotion.yml%23promote)

![image](https://user-images.githubusercontent.com/6123812/198068129-d8c724d9-6a60-4db1-af8d-7d2b502851c7.png)


## Booking office space
- [Office Space](https://unity3d.officespacesoftware.com/visual-directory/floors/536/neighborhoods/51): Select a date and book in your neighborhood (red one): 
![image](https://user-images.githubusercontent.com/6123812/198065048-264aa4f6-faf5-41c7-837e-9ca07fea3f55.png)

## Adding a new project to CI:
- Add your project
- Add it to the file: 
   - CI/UnityCI.Cookbook/Settings/ProjectListSettings.cs
   - CI/UnityCI.Cookbook/Settings/TestableProjectSettings.cs
- Run `Tools/CI/regenerate-ci.cmd` to properly generate the various recipes.
- Checkin the change files.

## Attach to debugger on mac
- If using Visual Studio Code: open command palette, select Attach to Unity Editor.

## Opening Test Projects in Packages
- Detailed explanations by xianen: https://unity.slack.com/archives/GETHTJA13/p1756395141900759?thread_ts=1756393658.079909&cid=GETHTJA13
- Open the project: `Tests/Gen/ByModule/Core-AsmDef`
- `perl utr.pl --suite=editor --testproject=“Tests/Gen/ByModule/Core-AsmDef” --testfilter=“Your Test”`
- `perl utr.pl --suite=editor --testproject=“Tests/Gen/ByModule/Lighting-AsmDef” --testfilter=“Your Test”`
- Scene Template: `up Tests/Gen/ByModule/SceneTemplateEditor-AsmDef`
- Lighting: `up Tests/Gen/ByModule/Lighting-AsmDef`
