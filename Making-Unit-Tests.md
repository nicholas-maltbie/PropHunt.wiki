We are using Unit tests in this project to ensure that the code performs as expected. Unit Tests in Unity3D are tests called `EditMode` tests. They are run while the program is in Editor mode (so not executing a live game). This is great for testing simple features concerning how the game is performing. If you want to read more about EditMode tests, see [Unity's Edit Mode vs. Play Mode](https://docs.unity3d.com/Packages/com.unity.test-framework@1.0/manual/edit-mode-vs-play-mode-tests.html) article in their testing manual.

# Creating a Test

In order to create a test, you must first create a file under the proper assembly. The assembly this project is using for EditMode tests is located at [Assets/Tests/EditModeTests/EditModeTests.asmdef](https://github.com/nicholas-maltbie/PropHunt/blob/master/Assets/Tests/EditModeTests/EditModeTests.asmdef). Any files created under the directory [Assets/Tests/EditModeTests](https://github.com/nicholas-maltbie/PropHunt/blob/master/Assets/Tests/EditModeTests) will be included in the edit mode tests. 

In order to create a new test, simply create a new C# script under this directory. In order to make this slightly easier to test ECS modules, there is a [ECSTestFixture](https://github.com/nicholas-maltbie/PropHunt/blob/master/Assets/Tests/Utils/ECSTestsFixture.cs) class from Unity to test these modules. Simply have your test class inherit from ECSTestFixture and add the decorator of `[TestFixture]` so the compiler knows this is a test fixture. 

An example test class with a setup, tear down, and example method is shown below
```C#
namespace PropHunt.Tests
{
    [TestFixture]
    public class ExampleTestClass : ECSTestsFixture
    {
        /// <summary>
        /// This method has the [SetUp] decorator, it will be run 
        /// before each test execution. Use this to setup common values for tests.
        /// </summary>
        [SetUp]
        public override void Setup()
        {

        }

        /// <summary>
        /// This method has the [TearDown] decorator, it will be run 
        /// after each test execution. Use this to reset common values 
        /// between and after tests tests.
        /// </summary>
        [TearDown]
        public override void TearDown()
        {

        }

        /// <summary>
        /// This method has the [Test] decorator, it will be run whenever
        /// this unit tests are executed for this group.
        /// </summary>
        [Test]
        public void TestValueTrue()
        {
            Assert.IsTrue(true);
        }
    }
}
```

# Writing Test Cases

This project utilizes the Moq Library to help with writing Unit Tests. If you want an example of how to write test cases and utilizing Moq and the ECS Test Fixture, look at the [CameraFollowSystemTests](https://github.com/nicholas-maltbie/PropHunt/blob/master/Assets/Tests/EditModeTests/Client/CameraFollowSystemTests.cs) class. We will look into the `CameraFollowSystem_MultipleTarget` method within the [CameraFollowSystemTests](https://github.com/nicholas-maltbie/PropHunt/blob/master/Assets/Tests/EditModeTests/Client/CameraFollowSystemTests.cs) class as an example test case.

There is a SetUp method that will first create the cameraFollow and ensure that a main camera exists.

```C#
/// <summary>
/// Ensure that the camera follow system will follow a moving object
/// </summary>
[Test]
public void CameraFollowSystem_MultipleTarget()
{
    // Create target entity1
    var cameraTarget1 = this.CreateTargetEntity();
    var cameraTarget2 = this.CreateTargetEntity();

    int playerId = 1;
    int notPlayerId = playerId - 1;
    this.CreateNetworkSingletons(playerId);

    Vector3 pos1 = new Vector3(1, 1, 1);
    Vector3 pos2 = new Vector3(-1, -1, -1);

    m_Manager.SetComponentData(cameraTarget1, new Translation {Value = pos1});
    m_Manager.SetComponentData(cameraTarget2, new Translation {Value = pos2});

    m_Manager.SetComponentData(cameraTarget1, new PlayerId {playerId = playerId});
    m_Manager.SetComponentData(cameraTarget2, new PlayerId {playerId = notPlayerId});
    
    // Ensure that camera moved to follow target 1
    this.cameraFollow.Update();
    this.AssertCameraTransform(pos1, CameraFollowSystemTests.StartingRotation);

    // Change target camera
    m_Manager.SetComponentData(cameraTarget1, new PlayerId {playerId = notPlayerId});
    m_Manager.SetComponentData(cameraTarget2, new PlayerId {playerId = playerId});

    // Ensure that camera moved to follow target 2
    this.cameraFollow.Update();
    this.AssertCameraTransform(pos2, CameraFollowSystemTests.StartingRotation);
}
```
This test will create two target entities using the `base.m_Manager` to spawn and set the component data of these two targets.
After the targets have been created, the `Update` method on the `cameraFollow` Component system is invoked.
Then the position of the main camera is compared with the new target positions using the `this.AssertCameraTransform` method (compares the position of the main camera and the given positions).

The main parts of this method are
1. setting up the entities and systems.
2. Invoking the update method on the system.
3. Assert that the method functioned as intended.

The `base.m_Manager` is of type EntityManager. This class's documentation can be found [here](https://docs.unity3d.com/Packages/com.unity.entities@0.14/manual/index.html) on the unity docs. This entity manager can create entities, systems, and get/set components of entities. Use this along with asserts to verify that your test is functioning properly.

# Running Tests

In order to run the editmode tests, Open the test runner window. In order to open the test runner window, click `Window` at the top, then go to `General`, then select `Test Runner`. This path is `Window > General > Test Runner` from the menu at the top of the deck. 

![Path to the test runner as Window > General > Test Runner](http://drive.google.com/uc?export=view&id=1OFUkktSY4DnxCoZmXY0GL7SoIDmBkXXW)

In order to run the editmode tests, select the `EditMode` option from the top of the `Test Runner` window and select the test you with to run from the dropdown menus. You can run the test by selecting `Run Selected` or run all the test by selecting `Run All`.

![Selecting and running some edit mode tests](http://drive.google.com/uc?export=view&id=13hTFl_UGTWkFsvWgs24lpvlD6aemujGo)

## View Code Coverage

To generate code coverage reports, you must first enable code coverage. To enable code coverage under your `Preferences`, open up `Preferences` window by going to `Edit > Preferences`. The edit button is to the right of the `File` button in the top left on the screen. In the `Preferences` menu, go to the `General` panel on the left side and enable the `Enable Code Coverage` option. This may require restarting unity to generate code coverage reports. This will lower the performance but you can disable this when not running tests. 

![Enable Code Coverage panel location and option selection](http://drive.google.com/uc?export=view&id=1HmLmvA-WxZJF7KGbnEsGMM03hG2QRZ9W)

Now whenever you run the tests a code coverage report will be generated under the folder `~/projects/PropHunt/CodeCoverage`.

If you want to edit the code coverage report settings, you can open the code coverage panel. To open the panel go to `Window > General > Code Coverage`. This is right below the `Test Runner` option. This code coverage panel and will let you edit various settings for the reports. The settings by default should be relatively normal.  

# Verify Test Coverage

We are attempting to reach full code coverage with unit tests. In order to check your code coverage, use the `CodeCoverage` module. You can do this by either using the TestRunner and CodeCoverage modules ([documentation link](https://docs.unity3d.com/Packages/com.unity.testtools.codecoverage@0.2/manual/CoverageTestRunner.html)) or by using the batch mode command. I recommend the command as it will align with how the performance check with the PR will evaluate your code coverage. 

Here is the format of the command to test your code coverage and generate a HTML report
```bash
Unity.exe \
    -batchmode \
    -projectPath ~/projects/PropHunt \
    -runTests \
    -testPlatform editmode \
    -testResults ~/projects/PropHunt/CodeCoverage/editmode-results.xml \
    -enableCodeCoverage \
    -coverageResultsPath ~/projects/PropHunt/CodeCoverage \
	-coverageOptions "generateHtmlReport;generateBadgeReport;assemblyFilters:-Unity.Entities.Tests.*,-Assembly*,-PropHunt.Generated,-PropHunt.Constants*;pathFilters:-*/Assets/NetCodeGenerated/*,-*/Assets/Tests/*"

```

The equivalent in powershell for windows
```powershell
Unity.exe `
    -batchmode `
    -debugCodeOptimization
    -burst-disable-compilation 
    -projectPath ~\Projects\PropHunt `
    -runTests `
    -testPlatform editmode `
    -testResults ~\Projects\PropHunt\CodeCoverage\editmode-results.xml `
    -enableCodeCoverage `
    -coverageResultsPath ~\Projects\PropHunt\CodeCoverage `
    -coverageOptions "generateHtmlReport;generateBadgeReport;assemblyFilters:-PropHunt.Test*,-EditModeTests,-Assembly*;pathFilters:-*/Assets/NetCodeGenerated/*"
```

You just need to substitue `~\Projects\PropHunt` with the pat to your project and `Unity.exe` with the path to your unity install. To find this check under Unity Hub at the Installs Menu. Click on the vertical three dots at the top right of the correct version of unity, and click show in explorer. It will give you the path to the install of Unity.exe. For example, mine is `D:\Unity\2020.1.5f1\Editor`. 

This will generate a HTML code coverage report that will visually show you what lines of code are and are not covered by your current editmode tests. 
This html report will have a summary of all the tests in addition to showing which lines are and are not covered by tests.


## Project Report
![Overall project report](http://drive.google.com/uc?export=view&id=1xr18qkRAPjmDkkmlDOHdhj2Loyl_roxv)

## Individual Lines of Code Covered
![Lines of code coverage](http://drive.google.com/uc?export=view&id=1H4BAKaMI8QJQZXglm5vOQeoVRP7wjtsD)
