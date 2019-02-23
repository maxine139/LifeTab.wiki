# Chrome Extension Dev Research

[Get Started](https://developer.chrome.com/extensions/getstarted)
- create manifest.json
	```
	{  
		"name":  "Getting Started Example",  
		"version":  "1.0",  
		"description":  "Build an Extension!",  
		"manifest_version":  2  
	}
	```
- register background scripts in manifest
- 

[**Storage API**](https://developer.chrome.com/apps/storage)
- permissions to access storage must be declared in manifest file 
- `storage.sync` vs `storage.local`
	- sync for storage across chrome browsers where user is logged in and has sync enabled
	
[Chrome APIs](https://developer.chrome.com/apps/api_index)

[Creating a Chrome Extension to Replace New Tab Page](https://medium.com/@ryanfarney/creating-a-chrome-extension-that-will-open-in-a-new-tab-bc06b7eb54aa)
> Written with [StackEdit](https://stackedit.io/).