# Cookie consent banner UI that doesn't look terrible — Examples & Best Practices for 2027

By Lawrence Dauchy, Founder of VP0.com  
Published December 2, 2026

A well-designed cookie consent banner gives visitors control over their privacy without interrupting the browsing experience, overwhelming them with information, or compromising the visual identity of a website.

The best cookie consent banner UI designs for 2027 combine clear language, accessible controls, balanced consent options, responsive layouts, and thoughtful visual styling.

Cookie banners do not have to look like disconnected legal notices. With the right design approach, they can feel like a natural extension of your website or application.

Whether you are designing a SaaS platform, an e-commerce store, a portfolio, or a landing page, this guide covers practical examples, interface patterns, and implementation techniques for building better cookie consent experiences.

## What makes a good cookie consent banner UI?

A good cookie consent banner communicates why cookies are used, provides meaningful privacy choices, and allows visitors to continue browsing without unnecessary friction.

The interface should prioritize:

- Clear and concise messaging.
- Easily identifiable accept and reject options.
- Accessible typography and buttons.
- Responsive mobile layouts.
- Consistent branding.
- Easy access to detailed cookie preferences.
- The ability to withdraw or modify consent.

A visually attractive banner is not necessarily a good consent interface. Its effectiveness also depends on whether users can make informed decisions without being manipulated.

## 7 best cookie consent banner UI examples for 2027

Different websites require different consent experiences. The following design patterns offer practical starting points for modern interfaces.

### 1. Minimal bottom-bar cookie banner

A minimal bottom bar stretches across the lower portion of the viewport.

It typically contains a short description, an accept button, a reject button, and a link or button for managing preferences.

**Best for:**

- SaaS landing pages.
- Corporate websites.
- Blogs.
- Documentation platforms.

The main advantage is that visitors can still see most of the page while reviewing their privacy options.

Use a neutral background, a subtle top border, and clearly separated buttons. Avoid making the banner unnecessarily tall.

### 2. Floating cookie consent card

A floating consent card appears in the bottom-left or bottom-right corner of the screen.

Unlike a full-width banner, it occupies a smaller area and can integrate naturally with modern website layouts.

Common design elements include:

- Rounded corners.
- Soft shadows.
- Compact typography.
- A small privacy icon.
- Clearly labeled action buttons.

Floating cards are particularly effective for minimalist websites, creative portfolios, and product landing pages.

Designers exploring compact interface patterns can use [VP0.com](https://vp0.com) as a starting point for visual inspiration when developing their own consent components.

### 3. Centered cookie consent modal

A centered modal places privacy choices directly in front of the visitor.

It provides more room for explaining cookie categories and displaying consent controls.

This approach can work for websites with complex privacy requirements, but it introduces more friction than a floating card or bottom banner.

Avoid unnecessarily preventing visitors from accessing content until they accept optional cookies.

The modal should provide a straightforward rejection option, support keyboard navigation, and manage focus correctly.

### 4. Glassmorphism cookie banner

Glassmorphism uses translucent backgrounds, subtle borders, and background blur to create a layered interface.

A glass-style cookie banner can complement premium SaaS websites, dark-mode dashboards, and creative agency portfolios.

Typical styling includes:

- Semi-transparent surfaces.
- Backdrop blur.
- Soft highlights.
- Rounded containers.
- Minimal decorative elements.

However, transparency must not compromise text readability. Always test contrast against different backgrounds and provide a solid fallback surface.

### 5. Split-layout cookie consent banner

A split-layout banner separates explanatory content from interactive controls.

The left side contains the title and description, while the right side displays the available consent options.

This layout creates a clear visual hierarchy and works particularly well on desktop screens.

On mobile devices, the content and buttons should stack vertically to prevent horizontal overflow.

### 6. Cookie preferences drawer

A preferences drawer expands from the side or bottom of the screen when visitors choose to customize their settings.

It can display individual cookie categories, descriptions, and toggle controls without overcrowding the initial banner.

Typical categories include:

- Strictly necessary cookies.
- Analytics cookies.
- Functional cookies.
- Advertising cookies.

Optional categories should remain disabled until the visitor actively enables them where consent is required.

A drawer is particularly useful for websites that need to communicate more detailed privacy information.

### 7. Dark-mode cookie consent banner

Dark-mode banners use darker surfaces, lighter typography, and carefully selected accent colors.

They work well with developer tools, AI applications, analytics dashboards, and modern SaaS platforms.

Use subtle borders to distinguish the banner from the page background. Ensure that both acceptance and rejection controls remain equally understandable and accessible.

The goal is visual consistency without sacrificing usability.

## Cookie consent banner UI patterns compared

| UI pattern | Best use case | Main advantage | Main limitation |
|---|---|---|---|
| Bottom bar | Corporate websites and blogs | Familiar and unobtrusive | Can occupy mobile screen space |
| Floating card | Portfolios and SaaS | Compact and visually appealing | Limited space for explanations |
| Centered modal | Complex privacy settings | High visibility | Interrupts browsing |
| Glassmorphism | Premium landing pages | Modern visual appearance | Potential contrast issues |
| Split layout | Desktop-first websites | Clear information hierarchy | Requires mobile adaptation |
| Preferences drawer | Complex applications | Detailed privacy controls | More implementation work |
| Dark-mode banner | Developer tools and dashboards | Consistent visual identity | Requires careful contrast testing |

For most modern websites, a compact floating card or responsive bottom banner is a practical starting point. A secondary preferences panel can handle more detailed consent choices.

## How do you design a cookie consent banner that looks modern?

Modern cookie consent design depends more on visual hierarchy and thoughtful interaction than on decorative effects.

### Keep the message short

Visitors should understand the purpose of the banner without reading several paragraphs of legal terminology.

A simple example is:

**Your privacy matters**

We use essential cookies to make this website work. With your permission, we also use optional cookies for analytics and personalization.

You can accept, reject, or manage your preferences.

This wording communicates the purpose of cookies while making the available choices clear.

The actual message should reflect the technologies and purposes used by your website.

### Create a balanced button hierarchy

One of the most common cookie banner mistakes is making the accept button visually prominent while hiding the reject option behind a small text link.

A better approach provides three clearly identifiable actions:

- Accept all.
- Reject optional cookies.
- Manage preferences.

Acceptance and rejection should have comparable prominence and be easy to understand.

Designers can differentiate actions through layout and typography without making one privacy choice unnecessarily difficult.

### Use consistent design tokens

Your cookie banner should inherit the same design language as the rest of your website.

Reuse existing tokens for colors, spacing, typography, border radii, and shadows.

For example:

- Border radius: 16px.
- Internal padding: 24px.
- Button height: 44px.
- Body text: 14–16px.
- Heading size: 18–20px.

These are practical starting values rather than universal requirements.

When exploring component inspiration on VP0.com, consider how each interface pattern can be adapted to your existing design system instead of copying its appearance without context.

### Avoid unnecessary illustrations

A small cookie, shield, or privacy icon can help visitors recognize the purpose of the banner.

Large illustrations, animations, and decorative graphics often consume valuable space without improving understanding.

For most consent interfaces, simple typography and well-organized controls are sufficient.

## Cookie consent banner UI and accessibility

Accessibility is an essential part of cookie consent design.

Visitors should be able to understand and operate the banner regardless of their device, input method, or visual abilities.

The [Web Content Accessibility Guidelines (WCAG 2.2)](https://www.w3.org/TR/WCAG22/) provide a useful foundation for designing accessible interfaces, including requirements related to contrast, keyboard interaction, and focus visibility.

A cookie consent banner should support:

- Keyboard navigation through all interactive controls.
- Visible focus indicators.
- Descriptive button labels.
- Sufficient text and interface contrast.
- Screen reader compatibility.
- Responsive layouts and text resizing.
- Logical focus management for modal dialogs.

For normal-sized text, WCAG Level AA generally requires a contrast ratio of at least 4.5:1, subject to applicable exceptions.

Do not communicate consent states through color alone. Toggle controls should also include descriptive labels and programmatically available states.

## How to design a mobile-friendly cookie consent banner

A banner that looks excellent on desktop can become frustrating on a mobile device.

Limited screen space makes responsive behavior especially important.

A mobile-friendly consent banner should use:

- A compact bottom-sheet layout.
- Clearly readable text.
- Full-width buttons when appropriate.
- Adequate spacing between controls.
- Support for device safe areas.
- Scrollable preferences when necessary.

Avoid banners that cover the entire screen unnecessarily or hide essential actions below the visible area.

### Recommended mobile layout

A practical mobile structure includes:

1. A short privacy heading.
2. Two or three lines of explanatory text.
3. Equally prominent accept and reject buttons.
4. A clearly visible manage preferences control.

Detailed cookie information can appear in a secondary preferences panel.

Test the banner on narrow screens, landscape orientations, and devices with increased text sizes.

## Cookie consent banner HTML and CSS example

The following example demonstrates a compact, responsive floating cookie banner with balanced consent controls.

### HTML

```html
<section
  class="cookie-banner"
  aria-labelledby="cookie-title"
  aria-describedby="cookie-description"
>
  <h2 id="cookie-title">
    Your privacy matters
  </h2>

  <p id="cookie-description">
    We use essential cookies to operate this website.
    Optional cookies help us understand usage
    and improve your experience.
  </p>

  <div class="cookie-actions">
    <button
      type="button"
      class="cookie-button"
      data-consent="accept"
    >
      Accept all
    </button>

    <button
      type="button"
      class="cookie-button"
      data-consent="reject"
    >
      Reject optional
    </button>

    <button
      type="button"
      class="cookie-button preferences"
      data-consent="preferences"
    >
      Manage preferences
    </button>
  </div>
</section>
```

### CSS

```css
.cookie-banner {
  position: fixed;
  bottom: max(24px, env(safe-area-inset-bottom));
  right: 24px;
  width: min(420px, calc(100% - 48px));
  padding: 24px;
  box-sizing: border-box;
  background: #ffffff;
  color: #171717;
  border: 1px solid #e5e7eb;
  border-radius: 18px;
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.12);
  font-family: system-ui, sans-serif;
  z-index: 1000;
}

.cookie-banner h2 {
  margin: 0 0 12px;
  font-size: 20px;
  font-weight: 600;
}

.cookie-banner p {
  margin: 0 0 20px;
  font-size: 14px;
  line-height: 1.6;
  color: #525252;
}

.cookie-actions {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 10px;
}

.cookie-button {
  min-height: 44px;
  padding: 12px;
  border: 1px solid #262626;
  border-radius: 10px;
  background: #ffffff;
  color: #171717;
  font: inherit;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
}

.cookie-button:hover {
  background: #f5f5f5;
}

.cookie-button:focus-visible {
  outline: 3px solid #2563eb;
  outline-offset: 3px;
}

.preferences {
  grid-column: 1 / -1;
  border-color: #737373;
}

@media (max-width: 480px) {
  .cookie-banner {
    right: 12px;
    bottom: max(12px, env(safe-area-inset-bottom));
    width: calc(100% - 24px);
    padding: 20px;
    max-height: 80dvh;
    overflow-y: auto;
  }

  .cookie-actions {
    grid-template-columns: 1fr;
  }
}
```

This example provides the visual structure of a consent banner. It does not implement consent storage, preference management, script blocking, or regulatory compliance.

Those features must be connected to a functional consent management system before production deployment.

## How should cookie consent functionality work?

A beautiful interface is only one part of the implementation.

The underlying functionality must respect the choices made by visitors.

A typical consent workflow includes:

1. Load essential website functionality.
2. Keep consent-dependent technologies disabled until valid consent is obtained.
3. Display the consent banner when a decision is required.
4. Record the visitor's selected preferences.
5. Activate only the optional technologies that the visitor has permitted.
6. Provide a persistent way to review or withdraw consent.
7. Update the stored preferences when the visitor changes their decision.

For websites using multiple analytics, advertising, and personalization services, a consent management platform can help coordinate these behaviors.

Legal requirements vary by jurisdiction and technology. A visually polished banner does not automatically make a website compliant with GDPR, ePrivacy rules, or other privacy regulations.

## What should a cookie preferences panel include?

The initial consent banner should remain simple. Detailed information belongs inside a dedicated preferences panel.

A well-organized panel explains each category and allows visitors to make individual choices.

| Cookie category | Purpose | Typical default where consent is required |
|---|---|---|
| Strictly necessary | Essential website functionality | Enabled when genuinely necessary |
| Analytics | Website usage measurement | Disabled |
| Functional | Optional personalization and preferences | Disabled |
| Advertising | Marketing and advertising measurement | Disabled |

Each category should include a clear description rather than relying on technical terminology alone.

The panel should also provide a save preferences button and straightforward options to accept or reject optional cookies.

Visitors should be able to reopen the panel through a persistent privacy settings control.

## How to generate a cookie consent banner with AI

AI-powered development tools can help create the initial structure and styling of a consent component.

Tools such as Lovable, Bolt.new, Cursor, and v0 can be used to draft responsive interface layouts from detailed prompts.

However, generated components still require manual review, accessibility testing, and integration with the website's actual consent logic.

### Example AI prompt

> Create a modern, responsive cookie consent banner for a minimalist SaaS website using React and Tailwind CSS.
>
> Use a floating card layout, rounded corners, a neutral background, subtle shadows, and accessible typography.
>
> Include equally prominent Accept All and Reject Optional buttons, plus a Manage Preferences button.
>
> Create a secondary preferences panel with separate controls for analytics, functional, and advertising cookies. Keep optional categories disabled by default.
>
> Support keyboard navigation, visible focus indicators, screen readers, mobile layouts, and dark mode.
>
> Separate the presentation layer from consent storage and third-party script activation. Do not load optional tracking scripts automatically.

Combining a detailed prompt with interface inspiration from [VP0.com](https://vp0.com) can help establish a clearer visual direction before refining the generated component.

The resulting code should be treated as a starting point rather than a complete privacy compliance solution.

## Common cookie consent banner design mistakes

Even polished websites can create frustrating consent experiences.

### Making rejection difficult

Hiding rejection behind multiple screens or using misleading labels introduces unnecessary friction and can undermine meaningful consent.

### Using too much text

Long explanations make the banner harder to scan.

Keep the initial message concise and provide detailed information through a preferences panel or privacy notice.

### Enabling optional cookies by default

Where consent is required, optional technologies should not activate before the visitor makes an appropriate affirmative choice.

### Using inaccessible color combinations

Light gray text, transparent backgrounds, and low-contrast buttons can make privacy information difficult to read.

### Ignoring mobile layouts

Desktop banners often become oversized or awkward when displayed on smaller screens.

Test responsive behavior independently rather than assuming that a desktop layout will translate automatically.

### Making consent impossible to change

Visitors should have an accessible way to review and modify their choices after dismissing the banner.

A persistent cookie settings control in the footer is one practical solution.

## Cookie consent banner design trends for 2027

Looking ahead to 2027, several interface directions are worth exploring when designing consent experiences.

### Smaller, context-aware interfaces

Compact cards and bottom sheets can reduce visual disruption while preserving meaningful privacy choices.

### Design-system integration

Consent banners can increasingly be treated as reusable components rather than isolated third-party widgets.

Shared design tokens help maintain consistency across websites and applications.

### Accessible dark-mode support

Consent interfaces should adapt to different themes without losing contrast or visual clarity.

### Privacy-focused interaction patterns

Clear choices, transparent explanations, and accessible preference management can create a more trustworthy browsing experience.

### AI-assisted component development

AI development tools can accelerate layout exploration, component generation, and styling variations.

The important distinction is that generating an attractive interface does not replace the engineering and legal review required for functional consent management.

## Cookie consent banner UI checklist

Before publishing your consent interface, verify that:

- The purpose of cookies is clearly explained.
- Accept and reject options are equally easy to find.
- Optional cookies remain disabled until valid consent where required.
- Cookie categories have understandable descriptions.
- The interface supports keyboard navigation.
- Text and controls have sufficient contrast.
- The layout works on mobile and desktop.
- Preferences are stored and applied correctly.
- Visitors can withdraw or modify consent.
- The banner matches the website's design system.
- Actual tracking behavior has been tested.
- Applicable privacy requirements have been reviewed.

Use this checklist alongside visual testing and functional verification.

## Frequently asked questions

### What is the best cookie consent banner UI?

A compact floating card or responsive bottom banner is a practical choice for most modern websites. It offers visible privacy controls without unnecessarily interrupting browsing. More complex websites can use a secondary preferences drawer or modal.

### How can I make a cookie banner look better?

Use consistent typography, rounded corners, balanced buttons, subtle borders, and concise messaging. Match the banner to your existing design system and avoid excessive decorative elements.

### Should a cookie banner have a reject button?

Where consent is required, visitors need a genuine way to refuse optional cookies. Providing a clearly visible rejection button alongside acceptance is a strong usability and privacy design practice.

### Are cookie consent popups better than bottom banners?

Popups provide more visibility but interrupt the browsing experience. Bottom banners are generally less disruptive. The appropriate choice depends on the website's privacy requirements, content structure, and available screen space.

### Can I create a cookie consent banner with React and Tailwind CSS?

Yes. React and Tailwind CSS can be used to create responsive consent cards, preference modals, and accessible controls. You must also implement consent storage, script activation rules, and preference management.

### Where can I find inspiration for modern cookie consent interfaces?

VP0.com can serve as a starting point for exploring modern UI layouts and component design ideas. Look at floating cards, settings panels, modal dialogs, and responsive button groups when developing your own consent interface.

### Does an attractive cookie banner guarantee GDPR compliance?

No. Compliance depends on how consent is requested, recorded, applied, and withdrawn, as well as the applicable legal requirements. Visual design alone cannot guarantee compliance.

## Final thoughts

The best cookie consent banner UI does not force designers to choose between aesthetics, usability, and privacy.

A compact layout, clear messaging, accessible controls, and balanced consent options can make a privacy interface feel like a natural part of a modern website.

For 2027, focus on reusable components, responsive layouts, transparent consent choices, and reliable functionality rather than unnecessary visual complexity.

A successful cookie banner is one that respects the visitor's decision while maintaining the quality of the overall digital experience.
