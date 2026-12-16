---
title: Rewarded Video HUD Beta
description: Join the closed beta for Rewarded HUD, a drag-and-drop template that adds a Rewarded Video placement to your game without writing new UI code.
hideInPageNavigation: true
---

<style>{`
  main h1 { display: none !important; }
  .hud-hero {
    display: grid;
    grid-template-columns: 7fr 5fr;
    gap: 40px;
    align-items: center;
    border-radius: 16px;
    padding: clamp(28px, 5vw, 56px);
    background: var(--color-surface-200);
    border: 1px solid var(--color-stroke-default);
  }
  .hud-img {
    width: 100%;
    height: auto;
    display: block;
    border-radius: 14px;
    border: 1px solid var(--color-stroke-default);
  }
  .hud-grid-3 {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 24px;
  }
  .hud-grid-2 {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 24px;
  }
  .hud-grid-setup {
    display: grid;
    grid-template-columns: 6fr 6fr;
    gap: 40px;
    align-items: center;
  }
  .hud-acc-item {
    background: var(--color-surface-100);
    border-bottom: 1px solid var(--color-stroke-default);
  }
  .hud-acc-item:first-child { border-top-left-radius: 14px; border-top-right-radius: 14px; }
  .hud-acc-item:last-child { border-bottom: 0; border-bottom-left-radius: 14px; border-bottom-right-radius: 14px; }
  .hud-acc-header {
    width: 100%;
    border: 0;
    background: transparent;
    text-align: left;
    padding: 18px 22px;
    cursor: pointer;
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 12px;
    align-items: center;
    font: inherit;
    color: inherit;
  }
  .hud-acc-header:hover { background: var(--color-state-hover); }
  /* Foundation UI icon-regular-chevron-large-right, drawn as a mask the same way Foundation's .icon class does. */
  .hud-acc-caret {
    font-size: 14px;
    width: 1em;
    height: 1em;
    background-color: var(--color-content-emphasis);
    -webkit-mask: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32' width='32' height='32'%3E%3Cpath d='M22.7071 16.7071C23.0976 16.3166 23.0976 15.6834 22.7071 15.2929L12.7071 5.29289C12.3166 4.90237 11.6834 4.90237 11.2929 5.29289C10.9024 5.68342 10.9024 6.31658 11.2929 6.70711L20.5858 16L11.2929 25.2929C10.9024 25.6834 10.9024 26.3166 11.2929 26.7071C11.6834 27.0976 12.3166 27.0976 12.7071 26.7071L22.7071 16.7071Z' fill='black'/%3E%3C/svg%3E") no-repeat center / 100% 100%;
    mask: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32' width='32' height='32'%3E%3Cpath d='M22.7071 16.7071C23.0976 16.3166 23.0976 15.6834 22.7071 15.2929L12.7071 5.29289C12.3166 4.90237 11.6834 4.90237 11.2929 5.29289C10.9024 5.68342 10.9024 6.31658 11.2929 6.70711L20.5858 16L11.2929 25.2929C10.9024 25.6834 10.9024 26.3166 11.2929 26.7071C11.6834 27.0976 12.3166 27.0976 12.7071 26.7071L22.7071 16.7071Z' fill='black'/%3E%3C/svg%3E") no-repeat center / 100% 100%;
    transition: transform 200ms ease;
    display: inline-block;
  }
  .hud-acc-item.open .hud-acc-caret { transform: rotate(90deg); }
  @media (forced-colors: active) {
    .hud-acc-caret { forced-color-adjust: none; background-color: CanvasText; }
  }
  .hud-acc-panel { max-height: 0; overflow: hidden; transition: max-height 280ms ease; }
  .hud-acc-item.open .hud-acc-panel { max-height: 900px; }
  .hud-acc-panel-inner { padding: 14px 22px 20px; line-height: 1.6; }
  .hud-video {
    width: 100%;
    aspect-ratio: 16 / 9;
    display: block;
    border-radius: 14px;
    border: 1px solid var(--color-stroke-default);
  }
  .hud-code {
    font-family: var(--config-code-font, monospace);
    font-size: 0.92em;
    padding: 1px 5px;
    border-radius: 4px;
    background: var(--color-surface-300);
  }
  @media (max-width: 744px) {
    .hud-hero,
    .hud-grid-3,
    .hud-grid-2,
    .hud-grid-setup {
      grid-template-columns: 1fr;
    }
  }
`}</style>

export const accent = 'var(--color-system-emphasis)';
export const darkSurface = 'var(--color-surface-200)';
export const darkBorder = 'var(--color-stroke-default)';
export const FORM_URL = `https://docs.google.com/forms/d/e/1FAIpQLSfTXaGmF5gUxXnOfOw9c6sEZBcG5yDM2KAYhM1Kcj1sfgh-QQ/viewform`;
export const FULL_INSTRUCTIONS_URL = '/production/promotion/rewarded-hud-installation-guide';
export const TEMPLATE_URL = '../../assets/monetization/rewarded-video-huds-preview/Single_Ad_Reward_HUD.rbxm';
export const INSTALL_VIDEO_EMBED_URL = `https://www.youtube-nocookie.com/embed/lSMbObih238`;
export const extendedFont = "'Builder Extended', var(--config-text-font, 'Builder Sans'), sans-serif";
export const h2Style = { fontFamily: extendedFont, fontSize: 32, fontWeight: 700, marginBottom: 8 };
export const blueBtn = { backgroundColor: accent, color: 'var(--color-extended-white-100)' };

export const DATA = {
hero: {
title: 'Get early access to Rewarded Video templates',
description: 'Add Rewarded Video to your game with a drag-and-drop HUD template in minutes, no coding needed. Implement and run 1,000 impressions by December 31 to be eligible for $100 in ad credits.',
cta: { label: 'Start now', href: FORM_URL },
image: { src: '../../assets/monetization/rewarded-video-huds-preview/flare-reward-hud.png', alt: 'In-game Rewarded HUD prompt offering a Flare item unlock with a Watch Ad button' },
},
credit: {
title: 'Earn $100 in Roblox Ads Manager credit',
steps: [
{ date: 'December 31', label: 'Implementation deadline', title: 'Join beta and implement', body: 'Self-serve using the [implementation guide](' + FULL_INSTRUCTIONS_URL + ') below.' },
{ date: 'December 31', label: 'Confirmation deadline', title: 'Confirm implementation', body: 'Submit the implementation form to confirm that you\'ve successfully implemented. To qualify, your game must record at least 1,000 Rewarded Video ad impressions by December 31.' },
{ date: 'January 31', label: 'Ad credit payout', title: 'Receive $100 credit', body: 'After Roblox verifies your December impressions, $100 in Ads Manager credit lands in your account by January 31.' },
],
},
stats: [
{ value: '$100', label: 'Ads Manager credit for each qualifying beta creator', caption: 'Payout by January 31' },
{ value: '2027', label: 'General availability for all creators. Beta gives you early access.', caption: 'Beta now open' },
],
setup: {
title: 'Set up in Studio in 5 minutes',
intro: 'Get everything you need to set up the HUD here: the [HUD Placement Installation Guides](' + FULL_INSTRUCTIONS_URL + '), the [Single_Ad_Reward HUD template](' + TEMPLATE_URL + '), and the installation video. Questions? Contact [adproductops@roblox.com](mailto:adproductops@roblox.com).',
stepsTitle: 'Setup steps',
steps: [
{ title: 'Check ad eligibility', body: 'Open the Creator Hub and check your game\'s ad eligibility status (for example, under Monetization > Ads > Eligibility or the Immersive Ads eligibility tab). Only eligible creators and experiences can take part in the beta.' },
{ title: 'Implement templates', body: 'Everything ships self-contained inside a single `Class.ScreenGui` named `Single_Ad_Reward`, with `Shared`, `ServerCode`, and `ClientCode` folders pre-wired. Drop it directly into `Class.StarterGui` without splitting its internal folders, then set `DevProductId` to your developer product\'s numeric ID and `PlacementId` to your ad placement ID from the Creator Hub. Make sure your existing `Class.MarketplaceService.ProcessReceipt` callback grants the reward when the ad completes.' },
{ title: 'Submit the implementation form', body: '[Submit the implementation form](' + FORM_URL + ') once you\'ve successfully implemented the HUD, with your email and Universe ID (not your Place ID), so we can track your implementation and follow up with you.' },
],
},
confirm: {
title: 'Confirm your Rewarded Video implementation',
description: 'Submit the implementation form after you\'ve implemented the Rewarded HUD in your experience. To qualify for $100 in Ads Manager credit, your game must record at least 1,000 Rewarded Video ad impressions by December 31.',
cta: { label: 'Open the implementation form', href: FORM_URL },
image: { src: '../../assets/monetization/rewarded-video-huds-preview/red-buddy-reward-hud.png', alt: 'In-game Rewarded HUD prompt offering a Red Buddy reward with a Watch Ad button' },
},
faq: {
title: 'Frequently asked questions',
items: [
{ q: 'How do I qualify for the $100 Ads Manager credit?', a: 'Implement the HUD: drop the `Single_Ad_Reward` `Class.ScreenGui` into `Class.StarterGui` and set your `DevProductId` and `PlacementId`. Then [submit the implementation form](' + FORM_URL + ') to confirm. Your game must record at least 1,000 Rewarded Video ad impressions by December 31, 2026. Once delivery is verified via your `PlacementId` telemetry, you\'ll receive $100 in Roblox Ads Manager credit by January 31.' },
{ q: 'Can I earn multiple credits if I have more than one eligible experience?', a: 'No. The $100 Ads Manager credit is limited to one per creator account. If you run Rewarded HUD placements across multiple universes, they all count toward the same account, which can receive the credit only once.' },
{ q: 'When will Rewarded HUD be available to all creators?', a: 'Joining this limited beta gives you early access to Rewarded HUD ahead of its planned general release to all creators in 2027.' },
{ q: 'Do I need to remove my existing Rewarded Billboards?', a: 'No. Rewarded HUD is a separate system with its own save data (`SingleAdRewardHUDData`), so you can run Rewarded HUD placements and Rewarded Billboards side by side in the same game.' },
{ q: "Why don't claims carry over between sessions in Studio?", a: 'To persist claim limits and cooldowns in Studio, open Game Settings, select Security, and enable Enable Studio Access to API Services. Without data store access enabled in Studio, claims only persist for the current play session.' },
{ q: 'Can I customize the HUD UI or run multiple HUDs?', a: 'Yes. You can restyle `HUDButton` and `RewardsContainer` however you like. Moving or resizing the default button disables auto-stacking and TopbarPlus docking for that instance. You can also duplicate `Single_Ad_Reward` in `Class.StarterGui` with distinct `PlacementId` values to run multiple independent HUD rewards.' },
],
},
};

{(() => {
const mb = (n) => ({ marginBottom: n });
const flexCol = { display: 'flex', flexDirection: 'column' };
const card = { background: darkSurface, border: `1px solid ${darkBorder}`, borderRadius: 14 };
const apiFolders = { Class: 'classes', Datatype: 'datatypes', Enum: 'enums' };

const renderCode = (code, key) => {
const m = code.match(/^(Class|Datatype|Enum)\.(\w+)(?:[.:](\w+))?/);
if (!m) return <code key={key} className="hud-code">{code}</code>;
const href = '/reference/engine/' + apiFolders[m[1]] + '/' + m[2] + (m[3] ? '#' + m[3] : '');
return <Link key={key} href={href}><code className="hud-code">{code.slice(m[1].length + 1)}</code></Link>;
};

const renderInline = (s) => s.split(/(`[^`]+`|\[[^\]]+\]\([^)]+\))/g).map((part, i) => {
if (part.startsWith('`')) return renderCode(part.slice(1, -1), i);
const link = part.match(/^\[([^\]]+)\]\(([^)]+)\)$/);
return link ? <Link key={i} href={link[2]} rel="noopener">{link[1]}</Link> : part;
});

const SectionHeader = ({ title, description }) => (

<div style={{ marginBottom: 24 }}>
<Typography component="h2" style={h2Style}>{title}</Typography>
{description && <Typography component="p" variant="body1" color="secondary">{renderInline(description)}</Typography>}
</div>
);

const CalendarIcon = () => (
<svg width={22} height={22} viewBox="0 0 24 24" fill={accent} aria-hidden="true" style={{ flexShrink: 0 }}>
<path d="M19 4h-1V2h-2v2H8V2H6v2H5c-1.11 0-1.99.9-1.99 2L3 20c0 1.1.89 2 2 2h14c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 16H5V10h14v10zm0-12H5V6h14v2zM7 12h2v2H7zm4 0h2v2h-2zm4 0h2v2h-2zm-8 4h2v2H7zm4 0h2v2h-2zm4 0h2v2h-2z" />
</svg>
);

const Hero = ({ title, description, cta, image }) => (

<div className="hud-hero" style={{ ...mb(72), marginTop: 8 }}>
<div>
<Typography component="div" style={{ fontFamily: extendedFont, fontSize: 'clamp(30px, 4.2vw, 44px)', fontWeight: 700, letterSpacing: '-0.01em', lineHeight: 1.08, marginBottom: 16 }}>{title}</Typography>
<Typography component="p" variant="largeLabel1" color="secondary" style={mb(24)}>{description}</Typography>
<Button variant="contained" size="large" href={cta.href} rel="noopener" style={blueBtn}>{cta.label}</Button>
</div>
<img className="hud-img" src={image.src} alt={image.alt} />
</div>
);

const Credit = ({ title, steps }) => (

<div style={mb(24)}>
<SectionHeader title={title} />
<div className="hud-grid-3">
{steps.map((s, i) => (
<div key={i} style={{ ...card, overflow: 'hidden', ...flexCol }}>
<div style={{ padding: '18px 24px', display: 'flex', alignItems: 'center', gap: 14, borderBottom: `1px solid ${darkBorder}`, background: 'var(--color-surface-300)' }}>
<CalendarIcon />
<div>
<Typography component="p" style={{ fontWeight: 700, lineHeight: 1.3 }}>{s.date}</Typography>
<Typography component="p" variant="smallLabel1" color="secondary">{s.label}</Typography>
</div>
</div>
<div style={{ padding: '22px 24px 26px', flex: 1, ...flexCol, gap: 10 }}>
<Typography variant="h5">{s.title}</Typography>
<Typography variant="smallLabel1" color="secondary">{renderInline(s.body)}</Typography>
</div>
</div>
))}
</div>
</div>
);

const Stats = ({ stats }) => (

<div className="hud-grid-2" style={mb(72)}>
{stats.map((s, i) => (
<div key={i} style={{ ...card, padding: '28px 28px 24px', ...flexCol, gap: 10 }}>
<Typography component="div" style={{ fontFamily: extendedFont, fontSize: 48, fontWeight: 700, lineHeight: 1 }}>{s.value}</Typography>
<Typography component="p" variant="largeLabel1" style={{ fontWeight: 600 }}>{s.label}</Typography>
<Typography component="p" variant="caption" color="secondary" style={{ fontFamily: 'var(--config-code-font, monospace)' }}>{s.caption}</Typography>
</div>
))}
</div>
);

const Setup = ({ title, intro, stepsTitle, steps }) => (

<div style={mb(72)}>
<SectionHeader title={title} description={intro} />
<div className="hud-grid-setup" style={{ alignItems: 'start' }}>
<div>
<Typography component="h3" variant="h5" style={mb(16)}>{stepsTitle}</Typography>
<div style={{ ...flexCol, gap: 20 }}>
{steps.map((s, i) => (
<div key={i} style={{ display: 'flex', gap: 12 }}>
<Typography component="span" variant="body1" style={{ fontWeight: 700, minWidth: 20 }}>{i + 1}.</Typography>
<div>
<Typography component="p" variant="body1" style={{ fontWeight: 700 }}>{s.title}</Typography>
<Typography component="p" variant="body1" color="secondary" style={{ marginTop: 4 }}>{renderInline(s.body)}</Typography>
</div>
</div>
))}
</div>
</div>
<iframe className="hud-video" src={INSTALL_VIDEO_EMBED_URL} title="Rewarded HUD installation video" frameBorder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowFullScreen />
</div>
</div>
);

const Confirm = ({ title, description, cta, image }) => (

<div className="hud-grid-setup" style={{ ...card, borderRadius: 16, padding: 'clamp(24px, 4vw, 40px)', ...mb(72) }}>
<img className="hud-img" src={image.src} alt={image.alt} />
<div>
<Typography component="h2" style={{ ...h2Style, marginBottom: 12 }}>{title}</Typography>
<Typography component="p" variant="largeLabel1" color="secondary" style={mb(24)}>{description}</Typography>
<Button variant="contained" size="large" href={cta.href} rel="noopener" style={blueBtn}>{cta.label}</Button>
</div>
</div>
);

const FAQ = ({ title, items }) => (

<div style={mb(16)}>
<SectionHeader title={title} />
<div style={{ border: `1px solid ${darkBorder}`, borderRadius: 14, overflow: 'hidden' }}>
{items.map((item, i) => (
<div key={i} className="hud-acc-item">
<button type="button" className="hud-acc-header" onClick={(e) => e.currentTarget.closest('.hud-acc-item')?.classList.toggle('open')}>
<Typography component="span" variant="largeLabel1" style={{ fontWeight: 600 }}>{item.q}</Typography>
<span className="hud-acc-caret" aria-hidden="true" />
</button>
<div className="hud-acc-panel">
<div className="hud-acc-panel-inner">
<Typography component="p" variant="smallLabel1" color="secondary">{renderInline(item.a)}</Typography>
</div>
</div>
</div>
))}
</div>
</div>
);

return (<>
<Hero {...DATA.hero} />
<Credit {...DATA.credit} />
<Stats stats={DATA.stats} />
<Setup {...DATA.setup} />
<Confirm {...DATA.confirm} />
<FAQ {...DATA.faq} />
</>);
})()}
