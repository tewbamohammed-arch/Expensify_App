# Expensify App - TLDR for Contributors

Quick reference guide for contributing to the Expensify App repository.

## Quick Start Commands

```bash
npm install          # Install dependencies
npm run web          # Start web dev server at https://dev.new.expensify.com:8082/
npm run ios          # Build iOS app
npm run android      # Build Android app
npm run test         # Run Jest tests
npm run typecheck    # TypeScript validation
npm run lint         # ESLint checks
npm run prettier     # Format code (MUST run before commits)
```

## Repository Overview

| Aspect | Details |
|--------|---------|
| **Stack** | React Native + TypeScript |
| **State** | Onyx (custom offline-first) |
| **Navigation** | React Navigation |
| **Platforms** | iOS, Android, Web, mWeb |
| **Node** | 20.19.5 (enforced) |

### Key Directories

```
src/
├── components/     # Reusable UI components (166+ dirs)
├── libs/           # Core functionality (122+ modules)
│   └── actions/    # Onyx action modules (IOU, Report, Policy, etc.)
├── pages/          # Screen components
├── hooks/          # Custom React hooks (41+)
├── styles/         # Styling system
├── types/          # TypeScript definitions
├── languages/      # i18n translations
├── ONYXKEYS.ts     # State store keys (critical file)
├── ROUTES.ts       # Navigation routes
└── CONST/          # Constants
```

### Path Aliases

```typescript
@components/*  → src/components/
@libs/*        → src/libs/
@hooks/*       → src/hooks/
@pages/*       → src/pages/
@userActions/* → src/libs/actions/
@styles/*      → src/styles/
@navigation/*  → src/libs/Navigation/
```

## Contribution Workflow

### 1. Find Issues
- **Help Wanted label**: https://github.com/Expensify/App/issues?q=label%3A%22Help+Wanted%22
- **Upwork jobs**: Search "expensify react native" on Upwork
- **Twitter**: @ExpensifyOSS

### 2. Submit Proposal (in GitHub issue)

```markdown
## Proposal

### Please re-state the problem that we are trying to solve in this issue.
[Clear problem statement]

### What is the root cause of that problem?
[Technical root cause - CRITICAL]

### What changes do you think we should make in order to solve the problem?
[Solution in plain English - NO CODE DIFFS]

### What alternative solutions did you explore? (Optional)
[Other approaches considered]
```

**Rules**:
- NO code diffs in proposals
- Must be DIFFERENT from existing proposals
- One proposal per person
- Wait for C+ review before updating extensively

### 3. Get Hired
1. C+ reviews proposal -> recommends to internal engineer
2. Internal engineer approves -> you get hired on Upwork
3. Post expected PR timeline in issue

### 4. Submit PR
- Sign commits with GPG
- Complete ALL author checklist items
- Test on ALL platforms (iOS, Android, Web, mWeb, MacOS)
- Include screenshots/videos for each platform
- Daily updates expected (5 days silence = abandoned)

### 5. Payment
- **Amount**: Typically $250/issue (variable)
- **Timing**: 7 days after production deploy (regression window)
- **Penalty**: 50% cut per regression found

## Code Style Essentials

### TypeScript
```typescript
// Use 'type', not 'interface'
type UserProps = {
    name: string;
    age: number;
};

// Strict typing preferred
type Status = "loading" | "success" | "error"; // NOT string

// No @ts-ignore without justification
```

### Components
```typescript
// Function components only
function MyComponent({name}: MyComponentProps) {
    return <Text>{name}</Text>;
}

// All props need types
type MyComponentProps = {
    /** User's display name */
    name: string;
};
```

### Onyx State
```typescript
import {useOnyx} from 'react-native-onyx';
import ONYXKEYS from '@src/ONYXKEYS';

// Hook-based access (preferred)
const [report] = useOnyx(`${ONYXKEYS.COLLECTION.REPORT}${reportID}`);

// Action modules handle mutations
import * as Report from '@userActions/Report';
Report.updateReport(reportID, data);
```

### Translations
```typescript
// All user-visible text must be localized
import useLocalize from '@hooks/useLocalize';

const {translate} = useLocalize();
const text = translate('iou.payElsewhere', {formattedAmount});
```

## Key People to Know

### Internal Team
| GitHub | Role |
|--------|------|
| @neil-marcellini | Engineer, C+ reviewer |
| @srikarparsi | Engineer |
| @JmillsExpensify | Engineer |
| @Julesssss | Engineer |
| @jasperhuangg | Engineer |

### Active Contributor+ (C+)
| GitHub | Notes |
|--------|-------|
| @abzokhattab | Very active reviewer |
| @cristipaval | Active C+ |
| @MrMuzyk | Active C+ |
| @brunovjk | Issue owner assignments |

### Automation
- **melvin-bot**: Auto-assigns reviewers, posts checklists
- **OSBotify**: Cherry-pick announcements

## Path to Contributor+ (C+)

### Requirements
1. **30 merged PRs** deployed to production
2. Follow all contribution guidelines
3. Timely bug fixes and communication
4. Clear communicator

### Benefits
- Same payment as contributor for reviewing ($250/review)
- Access to #contributor-plus Slack
- Can work on design docs and new features
- Path to full-time employment
- ~$100k/year potential

### Apply
Email contributors@expensify.com with:
1. GitHub username
2. Link to merged PRs
3. 3 challenging issues you solved

## Common Acronyms

| Acronym | Meaning |
|---------|---------|
| **ND/NewDot** | new.expensify.com (this app) |
| **OD/OldDot** | expensify.com (legacy) |
| **LHN** | Left Hand Navigation |
| **RHP** | Right Hand Panel |
| **IOU** | I Owe You (payment requests) |
| **BZ** | Bug Zero (internal team managing GH issues) |
| **C+** | Contributor+ |
| **GBR/RBR** | Green/Red Brick Road (UX indicators) |
| **VBA** | Verified Bank Account |
| **FAB** | Floating Action Button (+) |

## Testing Requirements

### Test Accounts
- Use `+` in email: `yourname+test1@gmail.com`
- Mark accounts as high-traffic via Google Form
- NEVER test with Concierge or real customers

### Platform Testing (Required for ALL PRs)
- [ ] iOS HybridApp
- [ ] iOS mWeb Safari
- [ ] Android HybridApp
- [ ] Android mWeb Chrome
- [ ] MacOS Chrome/Safari
- [ ] Web

## Issue #81349 Analysis (Example)

**Bug**: "Mark as Paid" opens bank account flow instead of marking paid

**Files involved**:
- `src/hooks/usePaymentOptions.ts` - Payment option definitions
- `src/libs/PaymentUtils.ts` - Payment utility functions
- `src/components/SettlementButton/index.tsx` - Pay button component
- `src/libs/actions/IOU/index.ts` - IOU action handlers

**Translation key**: `iou.payElsewhere` -> "Mark as paid"

**Status**: Deploy blocker, $250 bounty, active investigation

## Strategy for Building Reputation

### Phase 1: Learn (Weeks 1-4)
1. Read all contributing guides thoroughly
2. Comment helpful insights on issues (NOT proposals yet)
3. Study merged PRs to understand patterns
4. Set up dev environment and test locally

### Phase 2: Small Wins (Weeks 5-12)
1. Target small bugs ($250)
2. Focus on areas you understand
3. Write excellent proposals (root cause is KEY)
4. Over-communicate on PRs

### Phase 3: Build Momentum (Months 3-6)
1. Take on more complex issues
2. Help other contributors in issues
3. Join #expensify-open-source Slack
4. Aim for 30 merged PRs

### Phase 4: Contributor+ (Month 6+)
1. Apply for C+ once qualified
2. Start reviewing proposals
3. Work on design docs
4. Consider full-time opportunities

## Useful Links

- **Help Wanted Issues**: https://github.com/Expensify/App/issues?q=label%3A%22Help+Wanted%22
- **NewDot Help Docs**: https://help.expensify.com/new-expensify/hubs/
- **Upwork Jobs**: Search "expensify react native"
- **Slack Join Form**: https://forms.gle/Q7hnhUJPnQCK7Fe56
- **Style Guide**: contributingGuides/STYLE.md
- **PR Review Guidelines**: contributingGuides/PR_REVIEW_GUIDELINES.md

---

*Last updated: February 2026*
*Based on analysis of issue #81349 and recent repository activity*
