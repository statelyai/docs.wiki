Hello and thank you for your interest in contributing to the Stately docs!

## Writing

## Page structure

Pages should be structured roughly as follows:

1. Brief 1-2 sentence introduction. Similar to a dictionary definition.
2. Links to required reading for understanding this page (if absolutely necessary.)
2. Example based on a real-life software scenario. (For example a video player or login, not a dog or foo and bar.)
3. Further explanation of any details or nuances. (If necessary.)
4. How-tos, step-by-step instructions, or code examples with accompanying explanations. (If necessary.)
5. Any further information required for specific or unusual use cases. (If necessary.)
5. Related resources (If useful.)
5. General further resources (If useful.)

## Site structure

### File names and folder structure

Docusaurus uses file names and folder structure to determine its URL structure. So it’s best to choose a good file name and location from the start, to prevent broken URLs in the future!

#### File names should be simple and hyphen-separated



#### Do not put docs into subfolders

The docs pages are stored in the `/docs` folder. We should try to keep as many of the docs inside this flat folder structure (no subfolders) as the file structure determines the URL structure, and reorganizing pages could result in broken URLs in the future. XState-related docs are the exception, and should be kept inside the `/xstate` folder as their names may clash with other pages.
