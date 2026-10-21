# GitHub Copilot Instructions for RimWorld Modding: The Price Is Right (Continued)

## Mod Overview and Purpose

**Mod Name:** The Price Is Right (Continued)
**Description:** "The Price Is Right" mod enhances the trading system within RimWorld by adjusting the trade price mechanics when players conduct caravans. Continuing the work of Uuugggg, this mod aims to provide a more balanced trading experience, offering players improved market prices beyond the basic caravan bonus.

### Key Features and Systems
- **Enhanced Trade Prices:** Implements adjustments so that caravans can trade at prices closer to the market rate, moving away from the standard 2% bonus, and making trade a more viable economic strategy.
  
- **Balanced Difficulty:** Maintains the challenge by ensuring that bonuses are still tempered by selling penalties. Factors like game difficulty and caravan leader skill continue to influence trade success.
  
- **Mood Bonuses:** Adds mood boosts for colonists while on caravan, especially when provided with beds, enhancing the gameplay experience during trading expeditions.

## Coding Patterns and Conventions

### General Guidelines
- Consistently use PascalCase for method and class names, as evidenced by classes such as `PriceIsRightMod` and methods like `DoWindowContents`. 
- Maintain clear and descriptive naming conventions for members and methods to enhance readability.
- Group related utility methods logically, as done in `Listing_StandardExtensions.cs`.

### XML Integration
- XML files are used primarily for defining mod dependencies and injecting new definitions as seen in `About.xml` and `SampleDefInfectedThoughtDef.xml`.
- Utilize XML for seamless integration with RimWorld’s modding architecture, especially for thought definitions and translations.

## Harmony Patching

### Purpose of Harmony
- The mod relies on Harmony to patch and alter gameplay mechanics in a non-invasive manner. This allows you to maintain compatibility with other mods and future game updates.
- Example: `Settlement_TraderTracker_TradePriceImprovementOffsetForPlayer` employs a postfix patch to modify the default trade price calculations.

### Best Practices
- Ensure that patches are reversible and that they correctly handle exceptions to avoid game crashes.
- Use descriptive names for patch methods to clarify their purpose and target, such as `TradePriceImprovementOffsetForPlayer`.

## Suggestions for Copilot

### Improving Code with GitHub Copilot
- Use Copilot to rapidly generate boilerplate code for new features, especially when expanding existing XML definitions or creating new settings menus.
- Leverage Copilot's suggestions for refactoring existing code to improve efficiency and readability.
- Use Copilot to brainstorm and implement utility methods or classes that align with existing coding conventions and patterns.
  
### XML Definition and Injection
- Copilot can assist in writing complex XML injections by suggesting common RimWorld XML patterns and structures.
- Utilize Copilot to create localization templates more efficiently, ensuring support for multiple languages with minimal manual effort.

## Conclusion

This guide provides a comprehensive starting point for mod developers working on or extending the "The Price Is Right (Continued)" mod. By adhering to these conventions and utilizing Harmony patches effectively, developers can ensure a seamless and robust mod experience. Leverage tools like GitHub Copilot to accelerate development and maintain high code quality across your project.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

