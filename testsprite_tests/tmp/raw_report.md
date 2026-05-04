
# TestSprite AI Testing Report(MCP)

---

## 1️⃣ Document Metadata
- **Project Name:** website
- **Date:** 2026-05-04
- **Prepared by:** TestSprite AI Team

---

## 2️⃣ Requirement Validation Summary

#### Test TC001 Full-viewport magenta background and caption render on landing page
- **Test Code:** [TC001_Full_viewport_magenta_background_and_caption_render_on_landing_page.py](./TC001_Full_viewport_magenta_background_and_caption_render_on_landing_page.py)
- **Test Error:** TEST FAILURE

The landing page does not match the expected magenta design or caption text.

Observations:
- The page background is a blue gradient, not a solid magenta across the full viewport.
- The caption text 'Perhatikan bahwa halaman ini seharusnya berwarna magenta.' is not present; the hero headline reads 'Wujudkan Impian Punya PC Rakitan'.
- **Test Visualization and Result:** https://www.testsprite.com/dashboard/mcp/tests/c07a033f-879f-42b4-aeac-52adf9a5ac58/99d0a3cc-8ff7-41b6-9ea5-ab91a534e523
- **Status:** ❌ Failed
- **Analysis / Findings:** {{TODO:AI_ANALYSIS}}.
---

#### Test TC002 Landing page matches PRD visual parity for color and content
- **Test Code:** [TC002_Landing_page_matches_PRD_visual_parity_for_color_and_content.py](./TC002_Landing_page_matches_PRD_visual_parity_for_color_and_content.py)
- **Test Error:** TEST FAILURE

The landing page does not match the PRD reference: the background color and heading structure are incorrect.

Observations:
- The page shows a blue/teal gradient background rather than a full-viewport magenta background.
- The hero caption "jrcomptech hadir sebagai solusi untuk perakitan pc impian anda" and main heading "Wujudkan Impian Punya PC Rakitan" are present, but the page does not display six headings stacked clearly as H1 through H6 in the expected order.

- **Test Visualization and Result:** https://www.testsprite.com/dashboard/mcp/tests/c07a033f-879f-42b4-aeac-52adf9a5ac58/ff27bb9c-147a-4053-a3ee-26835a2f5337
- **Status:** ❌ Failed
- **Analysis / Findings:** {{TODO:AI_ANALYSIS}}.
---

#### Test TC003 H2–H6 headings render with correct text and vertical order
- **Test Code:** [TC003_H2H6_headings_render_with_correct_text_and_vertical_order.py](./TC003_H2H6_headings_render_with_correct_text_and_vertical_order.py)
- **Test Error:** TEST FAILURE

The expected H2–H6 headings with the exact Indonesian texts were not present on the page.

Observations:
- The page loaded at http://localhost:8000 and displays hero heading text 'Wujudkan Impian Punya PC Rakitan'.
- None of the headings with texts 'Ini adalah heading 2', 'Ini adalah heading 3', 'Ini adalah heading 4', 'Ini adalah heading 5', 'Ini adalah heading 6' were found.
- The page contains other headings such as 'Layanan Kami', 'Garansi 1 Bulan', and 'Konsultasi PC' which do not match the expected exact strings.
- **Test Visualization and Result:** https://www.testsprite.com/dashboard/mcp/tests/c07a033f-879f-42b4-aeac-52adf9a5ac58/1c07c75f-8394-4b86-8b43-153ec8446098
- **Status:** ❌ Failed
- **Analysis / Findings:** {{TODO:AI_ANALYSIS}}.
---

#### Test TC004 H1 heading text renders correctly
- **Test Code:** [TC004_H1_heading_text_renders_correctly.py](./TC004_H1_heading_text_renders_correctly.py)
- **Test Error:** TEST FAILURE

The landing page heading does not match the expected Indonesian text.

Observations:
- The page shows a large H1: "Wujudkan Impian Punya PC Rakitan".
- The expected exact H1 "Ini adalah heading 1" was not present on the page.
- The page remained on the landing screen with different content.
- **Test Visualization and Result:** https://www.testsprite.com/dashboard/mcp/tests/c07a033f-879f-42b4-aeac-52adf9a5ac58/7f1af7a5-f7b5-40b8-b74f-de7e9dda803c
- **Status:** ❌ Failed
- **Analysis / Findings:** {{TODO:AI_ANALYSIS}}.
---

#### Test TC005 Login modal opens from desktop Masuk button
- **Test Code:** [TC005_Login_modal_opens_from_desktop_Masuk_button.py](./TC005_Login_modal_opens_from_desktop_Masuk_button.py)
- **Test Visualization and Result:** https://www.testsprite.com/dashboard/mcp/tests/c07a033f-879f-42b4-aeac-52adf9a5ac58/28f15741-5c56-47a6-a758-4069f4a9b794
- **Status:** ✅ Passed
- **Analysis / Findings:** {{TODO:AI_ANALYSIS}}.
---

#### Test TC006 Login modal opens from mobile menu Masuk button
- **Test Code:** [TC006_Login_modal_opens_from_mobile_menu_Masuk_button.py](./TC006_Login_modal_opens_from_mobile_menu_Masuk_button.py)
- **Test Error:** TEST BLOCKED

The mobile navigation cannot be reached because the page is displayed in desktop layout and there is no mechanism in this environment to change the viewport to mobile.

Observations:
- The header shows desktop navigation (Beranda, Layanan, Kontak, Daftar, Masuk); the hamburger menu is not visible.
- Clicking the desktop 'Masuk' opened the login modal successfully (email and password fields and a submit button are visible).
- **Test Visualization and Result:** https://www.testsprite.com/dashboard/mcp/tests/c07a033f-879f-42b4-aeac-52adf9a5ac58/69e2d644-dbf4-41d7-98f3-496bbb714d1d
- **Status:** BLOCKED
- **Analysis / Findings:** {{TODO:AI_ANALYSIS}}.
---

#### Test TC007 Login modal closes with close button and Escape key
- **Test Code:** [TC007_Login_modal_closes_with_close_button_and_Escape_key.py](./TC007_Login_modal_closes_with_close_button_and_Escape_key.py)
- **Test Visualization and Result:** https://www.testsprite.com/dashboard/mcp/tests/c07a033f-879f-42b4-aeac-52adf9a5ac58/6a9deef0-b0e7-4b2d-849b-d588e7bdcd73
- **Status:** ✅ Passed
- **Analysis / Findings:** {{TODO:AI_ANALYSIS}}.
---

#### Test TC008 Switch link navigates from login modal to register modal
- **Test Code:** [TC008_Switch_link_navigates_from_login_modal_to_register_modal.py](./TC008_Switch_link_navigates_from_login_modal_to_register_modal.py)
- **Test Visualization and Result:** https://www.testsprite.com/dashboard/mcp/tests/c07a033f-879f-42b4-aeac-52adf9a5ac58/c3c411d0-2c4a-4516-b1a0-1bbedc9d95c6
- **Status:** ✅ Passed
- **Analysis / Findings:** {{TODO:AI_ANALYSIS}}.
---

#### Test TC009 Login submit with invalid credentials shows failure alert
- **Test Code:** [TC009_Login_submit_with_invalid_credentials_shows_failure_alert.py](./TC009_Login_submit_with_invalid_credentials_shows_failure_alert.py)
- **Test Visualization and Result:** https://www.testsprite.com/dashboard/mcp/tests/c07a033f-879f-42b4-aeac-52adf9a5ac58/69f3bb2f-88af-4ce8-b1e2-5cbfef6d86d3
- **Status:** ✅ Passed
- **Analysis / Findings:** {{TODO:AI_ANALYSIS}}.
---

#### Test TC010 Google login button initiates OAuth flow
- **Test Code:** [TC010_Google_login_button_initiates_OAuth_flow.py](./TC010_Google_login_button_initiates_OAuth_flow.py)
- **Test Visualization and Result:** https://www.testsprite.com/dashboard/mcp/tests/c07a033f-879f-42b4-aeac-52adf9a5ac58/52e9bf44-d423-4918-b263-096c0579bf36
- **Status:** ✅ Passed
- **Analysis / Findings:** {{TODO:AI_ANALYSIS}}.
---


## 3️⃣ Coverage & Matching Metrics

- **50.00** of tests passed

| Requirement        | Total Tests | ✅ Passed | ❌ Failed  |
|--------------------|-------------|-----------|------------|
| ...                | ...         | ...       | ...        |
---


## 4️⃣ Key Gaps / Risks
{AI_GNERATED_KET_GAPS_AND_RISKS}
---