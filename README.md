# Playwright Python (Async) Cheatsheet

A quick reference guide to commonly used **Playwright for Python** commands using the **asynchronous API**.

```python
import asyncio
from playwright.async_api import async_playwright, expect
```
## Browser Start and Close
```Python
async def main():
    async with async_playwright() as playwright:
        # Chromium
        browser = await playwright.chromium.launch()
        # Chrome
        browser = await playwright.chromium.launch(channel="chrome")
        # Microsoft Edge
        browser = await playwright.chromium.launch(channel="msedge")
        # Firefox
        browser = await playwright.firefox.launch()
        # WebKit (Safari)
        browser = await playwright.webkit.launch()

        # Your code here...

        await browser.close()  # optional, auto-closed at end

asyncio.run(main())
```

### Context Management
```Python
context = await browser.new_context()
await context.close()
```
### Element selection
Select elements using various locator strategies for reliable automation.
```Python
element = page.locator("#element")  # CSS
by_text = page.get_by_text("Submit")  # Text
by_label = page.get_by_label("Username")  # Label
by_role = page.get_by_role("button", name="Submit")  # ARIA role
by_ph = page.get_by_placeholder("Enter your email")  # Placeholder
by_alt = page.get_by_alt_text("Company Logo")  # Alt text
by_title = page.get_by_title("Close")  # Title attr
by_testid = page.get_by_test_id("submit-button")  # data-testid
```

### Page / Tab Management
```Python
page = await context.new_page()

# Wait for new page (e.g., target="_blank")
async with context.expect_page() as new_page_info:
    await page.locator('a[target="_blank"]').click()
new_page = await new_page_info.value

# List all pages
pages = context.pages

# Bring to front
await page.bring_to_front()

# Close page
await page.close()

# Check if closed
is_closed = page.is_closed()
```
### Page Information
```Python
url = page.url
title = await page.title()
```
### Page Assertions
```Python
await expect(page).to_have_url("https://example.com/dashboard")
await expect(page).to_have_title("Dashboard")
```
### Navigation
```Python
await page.goto("https://example.com")
await page.reload()
await page.go_back()
await page.go_forward()
```
### Element Selection
```Python
page.locator("#element")
page.get_by_text("Submit")
page.get_by_label("Username")
page.get_by_role("button", name="Submit")
page.get_by_placeholder("Enter your email")
page.get_by_alt_text("Company Logo")
page.get_by_title("Close")
page.get_by_test_id("submit-button")
```
### Waiting for Element States
```Python
await page.locator("#menu").wait_for(state="attached")
await page.locator("#menu").wait_for(state="visible")
await page.locator("#menu").wait_for(state="visible", timeout=1800000)  # 30 min
await page.locator("#menu").wait_for(state="hidden")
await page.locator("#menu").wait_for(state="detached")
```
### Element State
```Python
await page.locator("#el").text_content()
await page.locator("#el").inner_text()
await page.locator("#el").inner_html()
await page.locator("#el").get_attribute("href")
await page.locator("#input").input_value()
await page.locator("#el").bounding_box()

await page.locator("#el").is_visible()
await page.locator("#el").is_hidden()
await page.locator("#el").is_enabled()
await page.locator("#el").is_disabled()
await page.locator("#checkbox").is_checked()
await page.locator("#input").is_editable()
```
### Element Assertions
```Python
await expect(page.locator("#el")).to_be_attached()
await expect(page.locator("#el")).to_be_visible()
await expect(page.locator("#el")).to_be_hidden()
await expect(page.locator("#el")).to_contain_text("Welcome Master Bruce")
await expect(page.locator("#el")).to_contain_text("wElComE mAster bRuCe", ignore_case=True)
await expect(page.locator("#el")).not_to_contain_text("Error")
await expect(page.locator("#input")).to_have_value("Hello World")
await expect(page.locator("#multi")).to_have_values(["red", "green"])
await expect(page.locator("#el")).to_have_class("error")
await expect(page.locator("#el")).not_to_have_class("error")
await expect(page.locator("#el")).to_have_css("display", "block")
await expect(page.locator("#el")).to_have_attribute("alt-text", "Company Logo")
await expect(page.locator("#checkbox")).to_be_checked()
await expect(page.locator("#checkbox")).not_to_be_checked()
await expect(page.locator("#el")).to_be_enabled()
await expect(page.locator("#el")).to_be_disabled()
await expect(page.locator("#el")).to_be_focused()
```
### Click / Hover / Drag and Drop
```Python
await page.locator("#btn").click()
await page.locator("#btn").click(button="right")
await page.locator("#btn").dblclick()
await page.locator("#btn").click(modifiers=["Control"])
await page.locator("#btn").click(position={"x": 10, "y": 5})
await page.locator("#btn").hover()
await page.locator("#btn").hover(position={"x": 10, "y": 5})

await page.locator("#source").drag_to(page.locator("#target"))
```
### Mouse
```Python
await page.mouse.move(100, 200)
await page.mouse.click(100, 200)
await page.mouse.click(100, 200, button="right")
await page.mouse.dblclick(100, 200)
await page.mouse.down()
await page.mouse.up()
await page.mouse.wheel(0, 100)
```
### Form Interactions
```Python
await page.locator("#input").fill("Hello World")
await page.locator("#input").press("Enter")
await page.locator("#input").press("Control+A")
await page.locator("#input").press_sequentially("Hello", delay=100)
await page.locator("#input").clear()

await page.locator("#checkbox").check()
await page.locator("#checkbox").uncheck()

await page.locator("select").select_option("Red")
await page.locator("select").select_option(["Red", "Green"])
```
### Keyboard
```Python
await page.keyboard.press("Enter")
await page.keyboard.press("Control+A")
await page.keyboard.type("Hello World")
await page.keyboard.type("Hello World", delay=100)
await page.keyboard.down("Shift")
await page.keyboard.up("Shift")
```
### Focus & Scroll
```Python
await page.locator("#input").focus()
await page.locator("#input").blur()
await page.locator("#el").scroll_into_view_if_needed()
await page.locator("#el").select_text()
```

### File Upload & Download
```Python
# Upload
await page.locator('input[type="file"]').set_input_files("path/to/file.png")
await page.locator('input[type="file"]').set_input_files(["file1.png", "file2.png"])

# From memory
await page.locator('input[type="file"]').set_input_files([{
    "name": "data.txt",
    "mime_type": "text/plain",
    "buffer": b"Hello World"
}])
```
# Clear
```python
await page.locator('input[type="file"]').set_input_files([])
```
# Download
```python
async with page.expect_download() as download_info:
    await page.locator("#link").click()
download = await download_info.value
await download.save_as("report.pdf")
```
### Evaluate JavaScript
```Python
await page.evaluate("1 + 2")
await page.evaluate("() => alert('Hello')")
await page.evaluate("([a, b]) => a + b", [5, 10])
```
### Dialogs (alert, confirm, prompt)
```Python
page.on("dialog", lambda dialog: dialog.accept())
page.on("dialog", lambda dialog: dialog.accept("Hello World"))  # for prompt
page.on("dialog", lambda dialog: dialog.dismiss())
```
### Cookies
```Python
await context.cookies()
await context.add_cookies([{"name": "token", "value": "abc", "domain": ".example.com", "path": "/"}])
await context.clear_cookies()
```
### Viewport & Screenshots
```Python
page.viewport_size
await page.set_viewport_size({"width": 1280, "height": 720})
```
await page.screenshot(path="screenshot.png")
await page.screenshot(path="full.png", full_page=True)
await page.locator("#el").screenshot(path="element.png")
