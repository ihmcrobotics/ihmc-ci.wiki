# IHMC CI Roadmap

## Current Domain (sorted by high-level frustration)

- [developer] The system is too hard to maintain
    - CI annotations (i.e. IntegrationsCategory.SLOW) are statically coded
        - Solution: Use string linking, (i.e. "slow")<br>
        **Sylvain: At the end, how is that different? You still have to declare "static" strings to define the plans somewhere, right?<br>
        Duncan: It removes the need to publish a jar everytime the categories change. By "string linking", I mean that the categories are agreed upon between the bamboo.yml and the Java tests by the user being aware of the ones defined in the bamboo.yml. This is made safe through a `bambooSync` task that runs in the Bamboo compile plans to check and see if they match up.**
    - Test suite runner is complicated, custom JUnit 4 runner<br>
    **Sylvain: I assume you mean over-complicated. Can you add in several simple points what makes the test suite runner over-complicated?<br>Duncan: I want to delete this file because it reimplements functionality that is more safely and reliably provided by JUnit 5: [ContinuousIntegrationSuite](https://github.com/ihmcrobotics/ihmc-ci/blob/old-code/src/core-api/java/us/ihmc/continuousIntegration/ContinuousIntegrationSuite.java) In summary, it is used to selectively run tests based on the annotations they declare. And those annotations are custom ones provided by us, that are also a reimplementation of existing JUnit 4/5 functionality. (i.e. the JUnit 5 `@Tag` annotation and the JUnit 4 `@Category` annotation)**
    - Test plan modeling code to create load balanced jobs is complicated<br>
    **Sylvain: Same as the previous point. I suppose you might be questioning the approach used here: *having a dynamic number of jobs that each have a fixed max duration* vs *having a fixed number of jobs with distributed load resulting a dynamic job duration* or is it something totally different here?<br>
    Duncan: This [entire package](https://github.com/ihmcrobotics/ihmc-ci/tree/old-code/src/generator/java/us/ihmc/continuousIntegration) is dedicated to detecting tests based on source code and sorting them into generated test suites both by category and duration. It is hard to maintain because it is strongly coupled to both the `ihmc-build` plugin and `JUnit 4` and it is also pretty complex, taking time to get up to speed with it to make changes. Assuming that we can address the issues solved by it with out-of-the-box and simpler code, I want to retire it.**
    - JUnit 4 has limited functionality<br>
    **Sylvain: I think in general, we're ok saying that we should upgrade to JUnit 5. As usual I'd argue that we first want to make the transition with a minimum number of changes, then couple months after JUnit 5 transition is done, consider benefiting from some of the new features it brings in.**
        - It cannot run tests by category, custom test suite runner needed for that<br>
        **Sylvain: At the end here, I just feel like to highlight a feature of JUnit 5 rather than pointing a JUnit 4 limitation that has been an issue<br>
        Duncan: See the next bullet**
        - Solution: Switch to JUnit 5 which has built-in tag include/exclude
- [user] Not knowing if all tests are being run
    - Parser to detect tests is frail, builds incomplete model, this causes tests to be lost/forgotten
        - Solution: Use JUnit core discovery code directly, so the same list used when actually running the tests
- [user] Frustration with dynamic jobs, always having to enable/disable them
    - Potential solutions/alleviations:
        - Add additional annotations to separate by category (i.e. @Tag("footstep-planner-fast"))
        - (not-preffered) Give a number of static jobs on "as-needed" basis (i.e. atlas-test "fast" plan -> 10 jobs)
            - *Requires a software module to create and run test suites, which I hope to not have to maintain
- [user/developer] Needing to ask DevOps personel for help with basic tasks (i.e. Adding a new library, rerunning builds, annotating tests properly)
    - Solutions:
        - Documentation
        - Global YML configuration file put in simplest terms for IHMC devs (DevOps/bamboo.yml)
        - Easy to use "/rosie bamboo publish-specs" command anyone can run from anywhere
- [user] Not having the ability to run special needs tests without major infrastructure work
    - Hack in place for allocation tests
        - Because these need special JVM arguments that make everything VERY slow, we must run them separately<br>
        **Sylvain: Can we go to the simplest solution here, like adding an ALLOCATION plan in addition to FAST and SLOW?<br>
        Duncan: Unfortunately, that's not very simple. You have to release two of the most widely depended on libraries to make it happen: adding it to the [test suite generator/checkers, etc.](https://github.com/ihmcrobotics/ihmc-ci/tree/old-code/src/generator/java/us/ihmc/continuousIntegration), [adding the annoation to the old ihmc-ci-core-api](https://github.com/ihmcrobotics/ihmc-ci/blob/0.19.6/src/core-api/java/us/ihmc/continuousIntegration/IntegrationCategory.java), updating [the old ci Gradle plugin](https://github.com/ihmcrobotics/ihmc-ci/blob/0.19.6/src/main/java/us/ihmc/continuousIntegration/IHMCContinuousIntegrationGradlePlugin.java), and updating all projects build.gradle to the new release. Plus, I want users to be able to easily manage new categories without me needing to do all of that each time.**
        - Currently, we hijack the SLOW plan for this
        - Solution: String based dynamic categories defined in bamboo.yml
            - Setup a named categories to specify:
                - JVM args (including special ones like javaagent:allocation)
                - Memory requirements (-Xmx4g, etc.)
                - Scheduling (for nightly/slow, run plan every 6 hours, not by commit)
                - Minion requirements (CPU, GPU, etc) for Video and Gui categories
- [user] Can't run Video or GUI tests properly *So we used to be able to run these guys with our current hardware setup, do you know what has changed?*
    - Encroaches upon the "minion" space rather than CI
    - Solution: Create better setup and configuration procedures/automation for dynamically setting up minions
    - Solution: Research current problems with memory, GPU for running Video and GUI tests