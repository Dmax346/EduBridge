# Accessibility

EduBridge is meant to help students find learning resources and support. People should be able to use and contribute to the project in ways that work for them, including with a keyboard, a screen reader, or browser zoom.

This document describes our accessibility goals, expectations for contributions, how to report a barrier, and limitations in the current app. It is a guide, not a claim that the app has been verified against an accessibility standard.

## Priorities

We want students to be able to find resources, study tools, community support, saved items, and source information. We aim to make the app’s content clear and its controls usable with different input methods.

Contributions should work toward:

- Keyboard access to navigation, cards, and buttons
- Text that assistive technology can identify and read
- Clear labels and instructions
- Readable content at different zoom levels and window sizes
- Information that does not depend on color alone

We have not verified conformance to an accessibility standard or level.

## Contributor expectations

When changing a screen or adding a feature:

- Keep text clear and labels descriptive.
- Consider keyboard use, screen readers, zoom, and different screen sizes.
- Manually check the affected flow where possible. For example, try navigating between pages, opening a resource, and saving a favorite.
- In your pull request, describe what you checked and include the browser and assistive technology used, if relevant.
- Screenshots or recordings can help explain a visual issue, but are optional. Please remove personal information before sharing them.

Automated checks can help catch some issues, but a passing check does not show that a feature works for everyone.

## Reporting accessibility issues

Open an issue in this repository and start the title with **Accessibility:**. Include whatever details you can:

- Which page or task was affected
- What you tried and what happened
- What you expected to happen
- Your browser and operating system, if you know them
- Any assistive technology or input method involved, if relevant

You do not need to explain a disability or provide screenshots or recordings. Please do not include private personal information. If the issue form itself is difficult to use, contact the maintainer through the contact information on their GitHub profile.

### Severity

Maintainers will assign or confirm severity during triage. You do not need to choose a level when reporting.

- **Blocking:** A person cannot complete a core task, and there is no practical workaround. For example, a screen reader cannot find or operate the app’s main navigation.
- **Major:** A task is possible, but a significant barrier makes it very difficult. For example, a key page is hard to read at increased zoom.
- **Moderate:** A barrier causes extra effort or confusion, but the main task can still be completed.
- **Minor:** A small issue affects comfort or clarity without preventing a task.

### How we respond

The maintainer reviews reports as project time allows. There is no guaranteed response or fix timeline. When a report is being addressed, the maintainer should update the issue with its status and any known workaround. If a fix is made, reporters are welcome to check whether it resolves the barrier.

## Ownership and maintenance

The repository maintainer is responsible for reviewing accessibility reports and considering accessibility when changes affect the app’s interface or content.

This document should be reviewed after major interface changes and at least once a year. If accessibility ownership changes, the repository maintainer should update this section and the reporting instructions.

## Supported environments

EduBridge is a p5.js app displayed on a canvas. The current code creates a 380 by 590 pixel canvas. No specific browser, device, or assistive technology combinations have been formally verified, so we cannot promise support for particular combinations.

Feedback about browsers, devices, screen readers, keyboards, or other ways of using the app is welcome.

## Known limitations

In the current code:

- The interface is drawn on a canvas rather than built from individual page controls. Screen readers may not be able to identify the buttons, cards, or text.
- Navigation and card actions use mouse clicks; keyboard operation is not implemented in the code provided.
- Card pages scroll when the mouse moves near the top or bottom of the canvas. This may be difficult for people who do not use a mouse.
- The fixed canvas size may make content difficult to use in some window sizes or at increased zoom. This has not been evaluated.

There is no documented equivalent accessible version of the app yet. If you need a resource link or information that you cannot reach, report it using the process above and the maintainer can try to provide it in text.

## Feedback and improvements

Suggestions for improving this document or EduBridge’s accessibility practices are welcome through a repository issue or pull request. Report active barriers using the reporting process above.
