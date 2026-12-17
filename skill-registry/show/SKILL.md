---
name: show
description: "Show me a thing as a big picture in the chat, in place of long text. With no text after /show, read the previous messages and show what I must understand or decide. With text, show the thing that I name, such as a file, a folder, a plan, a diff, or data. Pick the visual that makes it clearest: a Mermaid chart, a diagram, a data chart, a screenshot, or a mockup. Use for /show."
disable-model-invocation: true
---

# Show

Long text loses me, because I must hold each part in my head. A picture holds the parts for me. Find what I need to see, read its real source, and draw it big in the chat.

## 1. Find the thing

- With text after `/show`, the text names the thing: a file, a folder, a plan, a diff, a config, data, or an idea.
- With no text, read the previous messages, back to my last request. Find what I must understand or decide, such as a flow, a change, a result, or a choice.
- To find it, ask which question I would ask if I read those messages now. The picture answers that question.
- When the messages hold two or more such things, draw one picture for each, the most important first.
- When the thing is not clear, do not ask me. Name your pick in the title of the picture. I correct a picture faster than I answer a question.

## 2. Read the real source

I trust a box more than a sentence, so a wrong box misleads me more than wrong text.

- Read the source before you draw. Open the file, list the folder, read the diff, query the data, or capture the screen.
- Do not draw from memory, also when you read or wrote the thing earlier in this conversation. It can be different now.
- Copy each name, number, and path exactly.
- Write "unknown" for a fact that you do not have. Do not invent a box, a number, a link, or a screen.
- For an idea with no source, draw only what I said. Mark each part that you add as your guess.
- Keep this turn read-only. Change nothing, start no job, and send nothing. I called `/show` to see a thing, not to change it.

## 3. Pick the visual

Pick the visual from my question, not from the topic. One system needs a flowchart for "what happens when" and a box diagram for "what is inside".

When I name a thing and ask no question, use the shape of the thing. A procedure is a flow, a folder is a tree, and a diff is a before and after.

| My question | Visual |
|---|---|
| What happens, and in what order? | Flowchart in one direction |
| Who calls whom, and when? | Sequence diagram |
| Which states does it have, and what moves it between them? | State diagram |
| What is inside it, or how is it arranged? | Box diagram or tree |
| How does the data connect? | Schema diagram |
| When does each part happen? | Timeline with one lane for each track |
| Which option do I pick? | Cards side by side, with your pick marked |
| What changed? | Two panels, before and after, with each change marked |
| How much, or which way does it move? | Small chart: bars to compare, a line for a trend |
| Where does each item stand? | Cards with one color for each state |
| How does the screen look or behave now? | Screenshot, or a GIF for a behavior |
| How will a new screen look? | Mockup, marked as a mockup |
| Where do things sit in space? | Drawing, or a generated image when an image tool is available |
| How does it work inside? | Drawing of the mechanism, not boxes about it |

The table does not list every visual. When no row fits, make the visual that answers my question. When two rows fit, pick the visual with fewer parts.

Mermaid draws a flowchart, a sequence diagram, a state diagram, a schema, or a gantt plan from text. Use Mermaid when the layout is the hard part and the surface renders it. Draw the visual yourself when the boxes need real content, big labels, or color.

## 4. Draw it big in the chat

Pick the surface from the thing:

| Surface | Use it when |
|---|---|
| A visual tool that renders in the chat, such as `show_widget` | This is the default. |
| An Artifact page | The visual needs web images, such as product photos, because the chat tool blocks most of them. Or it needs more than one screen. Or I want to keep or share it. |
| A screenshot, or a GIF | The thing is a real screen. |
| A Mermaid code block | The visual goes in a file that GitHub renders, such as a PR body or a doc. |
| Short plain lines, one for each box, in order | You have no other surface. |

- If the visual tool has a guide, read it before you draw. Keep its limits when they are lower than the limits here.
- For a real screen, open the page or the app and capture it. If you cannot capture it, tell me, and do not draw it from memory.
- Do not put a Mermaid code block in the chat. There it shows as gray code, not as a picture.
- Do not write a local `.svg` or `.html` file unless I ask for one. I must open a local file, and later remove it.

Make the picture clear at a glance:

- Give it a short title that says what it shows and names the file, product, or tool. I can see the picture alone, with no earlier message.
- Put the real content in each box: the real names, numbers, and paths. A box with only a label tells me nothing.
- Use at most 8 boxes, because I cannot hold more parts at one time. For a larger thing, draw an overview first. Then offer each part as a button, and draw a part only when I pick it.
- Use big labels and a few plain words in each box, the words that a person says out loud.
- Give each meaning one color, such as new, changed, waits on me, or risk. Add a legend of one line.

## 5. After the picture

Write one or two short lines under the picture: the main point, and what waits on me, if anything. Keep the active output style.

Do not say the picture again in words. A repeat is the long text that I called `/show` to skip.

- Good: "The retry runs before the timeout, so the timeout never fires. The fix waits on your yes."
- Bad: "The diagram shows three boxes. The first box is the request."

Always write at least one line, because a reply with only a picture can show as no output.

## Other skills

`/show` draws one thing and stops. Other skills do these tasks:

- `bro` says all your replies again as status cards.
- `catch-up` gets me back into a chat: what the work is, where it stands, what changed, and what waits on me.
- `teach` explains how and why a thing works, in depth.
