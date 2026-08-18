# 🎨 ChatBot Visual Guide

## Component Structure

```
┌─────────────────────────────────────────┐
│  Reports & Analytics Page               │
│  ┌───────────────────────────────────┐  │
│  │  Charts & Analytics               │  │
│  │                                   │  │
│  └───────────────────────────────────┘  │
│                                         │
│                            ┌─────────┐  │
│                            │   🤖   │ ← Floating Button
│                            └─────────┘  │
└─────────────────────────────────────────┘
```

## Chat Window Expanded

```
┌────────────────────────────────────┐
│ 🤖 AI Financial Assistant         │ ← Header (Gradient)
│    Reports & Analytics            │
├────────────────────────────────────┤
│                                    │
│  ┌──────────────────────────────┐ │
│  │ 👋 Hello! I'm your AI...    │ │ ← Welcome Message
│  └──────────────────────────────┘ │
│                                    │
│  ┌──────────────────────────┐     │
│  │ Show me monthly insights │     │ ← User Message
│  │                 10:30 AM │     │
│  └──────────────────────────┘     │
│                                    │
│     ┌───────────────────────────┐ │
│     │ Based on your data...    │ │ ← AI Response
│     │ 10:30 AM                 │ │
│     └───────────────────────────┘ │
│                                    │
│     ┌───────────────────────────┐ │
│     │ • • •                    │ │ ← Typing Indicator
│     └───────────────────────────┘ │
│                                    │
├────────────────────────────────────┤
│ Quick Actions:                     │
│ ┌────────────┐ ┌─────────────┐   │
│ │📊 Monthly  │ │🔮 Forecast  │   │ ← Quick Buttons
│ │   Insights │ │   Next Month│   │
│ └────────────┘ └─────────────┘   │
│ ┌────────────┐ ┌─────────────┐   │
│ │💰 Spending │ │🔍 Transaction│   │
│ │   Breakdown│ │   Details    │   │
│ └────────────┘ └─────────────┘   │
├────────────────────────────────────┤
│ ┌──────────────────────────┐ [→] │ ← Input Area
│ │ Ask me anything...       │     │
│ └──────────────────────────┘     │
└────────────────────────────────────┘
```

## Savings Goals Page Variant

```
┌────────────────────────────────────┐
│ 🤖 AI Financial Assistant         │
│    Savings Goals                  │
├────────────────────────────────────┤
│ (Chat Messages)                    │
├────────────────────────────────────┤
│ Quick Actions:                     │
│ ┌────────────┐ ┌─────────────┐   │
│ │💡 Saving   │ │📈 Goal      │   │
│ │   Tips     │ │   Tracking   │   │
│ └────────────┘ └─────────────┘   │
│                                    │
│ Select Goal for Tips:              │
│ ┌────────────────────────────────┐│
│ │ Choose a goal... ▼             ││ ← Goal Selector
│ └────────────────────────────────┘│
├────────────────────────────────────┤
│ ┌──────────────────────────┐ [→] │
│ │ Ask me anything...       │     │
│ └──────────────────────────┘     │
└────────────────────────────────────┘
```

## Message Flow

### User Clicks "Monthly Insights"
```
1. User clicks button
   ↓
2. "Show me monthly insights" added to chat (User)
   ↓
3. Loading indicator appears (AI typing...)
   ↓
4. API call: getAIInsights()
   ↓
5. Response added to chat (AI)
   ↓
6. Auto-scroll to bottom
```

### User Types Custom Question
```
1. User types: "How much did I spend on food?"
   ↓
2. User presses Enter or clicks Send
   ↓
3. Message added to chat (User)
   ↓
4. Input cleared
   ↓
5. Loading indicator appears
   ↓
6. API call: sendChatMessage(question, context)
   ↓
7. AI response added to chat
   ↓
8. Auto-scroll to bottom
```

## Color Scheme

```
Primary Gradient:   #00C49F → #00D4AA (Cyan/Teal)
Background:         #1a1a2e → #16213e (Dark Blue)
User Messages:      #00C49F background
AI Messages:        rgba(255,255,255,0.1) background
Text:               White
Borders:            rgba(137, 250, 255, 0.2) (Cyan)
Hover:              Scale(1.05) + Shadow
```

## Animations

### 1. **Chat Window Open**
```css
@keyframes slideUp {
    from: opacity 0, translateY(20px)
    to:   opacity 1, translateY(0)
}
Duration: 0.3s
```

### 2. **Message Appear**
```css
@keyframes fadeIn {
    from: opacity 0, translateY(10px)
    to:   opacity 1, translateY(0)
}
Duration: 0.3s
```

### 3. **Typing Indicator**
```css
@keyframes typing {
    0%, 60%, 100%: translateY(0)
    30%:           translateY(-10px)
}
Duration: 1.4s infinite
Delay: 0.2s between dots
```

### 4. **Welcome Icon**
```css
@keyframes wave {
    0%, 100%: rotate(0deg)
    25%:      rotate(20deg)
    75%:      rotate(-20deg)
}
Duration: 1s infinite
```

### 5. **AI Icon Bounce**
```css
@keyframes bounce {
    0%, 100%: translateY(0)
    50%:      translateY(-5px)
}
Duration: 2s infinite
```

## Responsive Breakpoints

### Desktop (> 768px)
- Window: 420px × 600px
- Position: Fixed bottom-right
- Button: 60px diameter

### Tablet (768px)
- Window: calc(100vw - 2rem) × calc(100vh - 10rem)
- Position: Fixed bottom-right
- Options: 1 column grid

### Mobile (< 480px)
- Window: calc(100vw - 1rem) × calc(100vh - 8rem)
- Button: 50px diameter
- Font-size: 0.85rem

## State Management

```typescript
// Component State
messages: Message[]          // Chat history
inputValue: string          // Current input
loading: boolean            // AI processing
isOpen: boolean            // Chat window visible
selectedGoalId: number     // For savings tips

// Message Type
interface Message {
    id: string              // Unique ID
    text: string            // Message content
    sender: 'user' | 'ai'   // Who sent it
    timestamp: Date         // When sent
}
```

## Error Handling

```
API Error
  ↓
Catch Block
  ↓
console.error(error)
  ↓
Add Error Message to Chat:
"Sorry, I encountered an error..."
  ↓
Set loading = false
```

## Quick Actions Map

### Reports Context:
```javascript
'monthly-insights'      → getAIInsights()
'forecast'             → getAIForecast()
'breakdown'            → getSpendingBreakdown()
'transaction-details'  → getTransactionDetails()
'personalized-insights'→ getPersonalizedInsights()
'categorization'       → Static message
```

### Savings Context:
```javascript
'saving-tips'   → getSavingTips(goalId) *requires selection
'goal-tracking' → getGoalTracking()
```

## Integration Points

### Reports Page:
```tsx
<ChatBot context="reports" />
```

### Savings Goals Page:
```tsx
<ChatBot 
    context="savings" 
    availableGoals={goals.map(g => ({ 
        id: g.id!, 
        goalName: g.goalName 
    }))}
/>
```

## CSS Classes Reference

| Class Name            | Purpose                    |
|-----------------------|----------------------------|
| .chatBotContainer     | Main wrapper              |
| .chatToggle           | Floating button           |
| .chatWindow           | Chat container            |
| .chatHeader           | Header section            |
| .messagesArea         | Message list              |
| .message              | Single message            |
| .userMessage          | User's message            |
| .aiMessage            | AI's message              |
| .welcomeMessage       | Initial greeting          |
| .typingIndicator      | Loading animation         |
| .quickOptions         | Options section           |
| .optionButton         | Quick action button       |
| .goalSelector         | Goal dropdown             |
| .inputArea            | Input section             |
| .chatInput            | Text input field          |
| .sendButton           | Submit button             |

---

## Testing Scenarios

### Scenario 1: First Time User
1. User opens Reports page
2. Sees floating 🤖 button
3. Clicks button
4. Sees welcome message
5. Clicks "Monthly Insights"
6. Gets AI response
7. Reads response
8. Types custom question
9. Gets personalized answer

### Scenario 2: Savings Goal Tips
1. User opens Savings Goals page
2. Has 3 active goals
3. Clicks chatbot
4. Selects "Vacation" goal from dropdown
5. Clicks "Saving Tips"
6. Gets goal-specific advice
7. Implements suggestions

### Scenario 3: Mobile User
1. User on mobile device
2. Chatbot button smaller (50px)
3. Opens chat - takes full screen
4. Options in single column
5. Smooth scrolling
6. Easy to type and send

---

## Performance Considerations

- **Lazy Loading:** ChatBot only renders when isOpen = true
- **Auto-scroll:** Only triggers on new messages
- **API Calls:** Debounced and cancellable
- **State Updates:** Batched with React 19
- **CSS:** Hardware-accelerated transforms
- **Memory:** Chat history limited (can add max messages)

---

## Accessibility

- ✅ Keyboard navigation (Tab, Enter, Esc)
- ✅ ARIA labels on buttons
- ✅ Focus management
- ✅ High contrast text
- ✅ Screen reader friendly
- ✅ Touch-friendly targets (min 44px)

---

This visual guide helps understand the chatbot's structure, behavior, and integration! 🎨
