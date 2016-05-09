Mobile platforms have browsers like Safari, Chrome, Firefox.  But there are
also _WebViews_, which allow Apps to display pages in some limited/controlled
manner.  Here, we track how different WebViews handle Tab management.

## Safari View Controller

- __New Tab__ - when a page tries creating a new tab, the page is simply redirected

## Chrome Custom Tabs

- __New Tab__ - a page can create a new tab
- __Displaying Tabs__ - only the current tab is visible
- __Navigating Tabs__ - paging back from a new tab with an empty history stack will close the tab, and navigate back to the previous tab

## Android WebView

- __New Tab__ - when a page tries creating a new tab, the page is simply redirected

## iOS WKWebView

- ?

## iOS UIWebView

- ?