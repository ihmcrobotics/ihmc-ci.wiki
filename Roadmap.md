# IHMC CI Roadmap

## Current Domain (sorted by high-level frustration)

- [developer] The system is too hard to maintain
    - CI annotations (i.e. IntegrationsCategory.SLOW) are statically coded
        - Solution: Use string linking, (i.e. "slow")<br>
        **Sylvain: At the end, how is that different? You still have to declare "static" strings to define the plans somewhere, right?**<br>
    - Test suite runner is complicated, custom JUnit 4 runner<br>
    **Sylvain: I assume you mean over-complicated. Can you add in several simple points what makes the test suite runner over-complicated?**
    - Test plan modeling code to create load balanced jobs is complicated<br>
    **Sylvain: Same as the previous point. I suppose you might be questioning the approach used here: *having a dynamic number of jobs that each have a fixed max duration* vs *having a fixed number of jobs with distributed load resulting a dynamic job duration* or is it something totally different here?**
    - JUnit 4 has limited functionality<br>
    **Sylvain: I think in general, we're ok saying that we should upgrade to JUnit 5. As usual I'd argue that we first want to make the transition with a minimum number of changes, then couple months after JUnit 5 transition is done, consider benefiting from some of the new features it brings in.**
        - It cannot run tests by category, custom test suite runner needed for that<br>
        **Sylvain: At the end here, I just feel like to highlight a feature of JUnit 5 rather than pointing a JUnit 4 limitation that has been an issue**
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
        **Sylvain: Can we go to the simplest solution here, like adding an ALLOCATION plan in addition to FAST and SLOW?**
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