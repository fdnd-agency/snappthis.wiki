In this wiki I am going to describe all the coding spikes I did on the webapplication SnappThis. From here we will determine which coding spike has the best RAPPE principles.

## Coding Spike Week 1

-- Retro Page Transition --

The Retro Page transition is a coding spike which is contributing the style of the SnappThis design. You can't fix a page transition with javascript, you have to use[ view transition API](https://developer.chrome.com/docs/web-platform/view-transitions) with it. However this only works on Chrome.

https://github.com/user-attachments/assets/72478903-a148-46b5-bae4-73e8eb331587

[Result](https://snappthis-git-138-coding-spike-1-view-6f2f02-miel775s-projects.vercel.app/group/6d82507e-9bc9-452e-a768-a1bb90d7a37d/snappmap/c9c7f69c-7e9c-4d2a-9e42-b28019df360f)

[Pull Request](https://github.com/fdnd-agency/snappthis/pull/175)

All the RAPPE principles is explained in this [issue](https://github.com/fdnd-agency/snappthis/issues/138). 

## Coding Spike Week 2

-- Outlandish Header Component --

This is a more out of the box idea. For this coding spike I also investigate a new CSS feature which is introduced in 2025. With this [link](ttps://2025.stateofcss.com/en-US/features/) I saw the scroll button is a feature introduced in 2025. Which I want to use for navigation through the snaps.


https://github.com/user-attachments/assets/c3a578da-3472-4d7c-9aa0-ca8db9afb413


At first I wanted to experiment with Astro Three.js but I didn't came far with this feature. Although the performance would be poor.

Result

[Pull Request](https://github.com/fdnd-agency/snappthis/pull/181)

The info about the RAPPE principles are noted in this [issue](https://github.com/fdnd-agency/snappthis/issues/141).

## Coding Spike Week 3

https://github.com/user-attachments/assets/dfafbf4f-4267-48ce-8d08-bafcb0c43983

For the last coding spike I wanted to get into the Christmas theme. How nice it would be to bring some atmosphere to a website to change its theme by its season?

[snappthis-git-149-coding-spike-week-3-miel775s-projects.vercel.app](https://snappthis-git-149-coding-spike-week-3-miel775s-projects.vercel.app/)

-- 
[Pull Request](https://github.com/fdnd-agency/snappthis/pull/184)

The coding spike RAPPE principles are noted in [this issue.](https://github.com/fdnd-agency/snappthis/issues/149)

**Which is the best?**
For the client is the best to use the first coding spike. It is a nice page transition which you can use easily between the pages. However to use this practical is a challenge because page transitions are only supported by Google Chrome. Performance and Accessibility wise it also scores the best.