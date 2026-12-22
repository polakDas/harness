# হারনেস হলো ইঞ্জিনের চারপাশের পুরো গাড়ি

AI মডেল একটা ইঞ্জিন: ভাবতে পারে, কিন্তু একা আপনার ফাইল খুলতে বা কাজ করতে পারে না। যে প্রোগ্রাম তাকে চাকা, হ্যান্ডেল আর ব্রেক দেয়, সেটাই **হারনেস (harness)**।

ছবির যেকোনো অংশে চাপ দিন।

## সাতটা অংশ, সাতটা কাজ

মডেল (ইঞ্জিন)

ভাবে আর সিদ্ধান্ত নেয়। এটা হারনেসের অংশ নয়, হারনেস একে চালায়।

নির্দেশ (হ্যান্ডেল, system prompt)

মডেল কে, কী করবে, কী করবে না।

টুল (চাকা, tools)

ফাইল পড়া, লেখা, ওয়েব খোঁজা। আসল দুনিয়ায় কাজ হয় এখানেই।

লুপ (চেইন, agent loop)

মডেলকে ডাকে, টুল চালায়, ফল ফেরত দেয়, আবার ডাকে।

অনুমতি (ব্রেক, permission)

ঝুঁকির কাজের আগে আপনাকে জিজ্ঞেস করে।

স্মৃতি (ছাদের বাক্স, messages)

মডেল নিজে আগের ডাক মনে রাখে না। তাই প্রতিবার পুরো কথাবার্তা আবার পাঠানো হয়।

সীমা (মিটার, max turns)

কত ধাপ পর্যন্ত চলবে। না থাকলে লুপ আর খরচ থামতে নাও পারে।

## চালিয়ে দেখুন: এক এক ধাপে লুপ

**আপনি** **হারনেস** **মডেল** **টুল**

### মডেল একটা টুল চাইল

read_file চালাও, path = notes.txt

মডেল নিজে ফাইল পড়ে না। সে শুধু অনুরোধ করে।

### স্মৃতিতে এখন যা আছে

1. আপনি: notes.txt পড়ে summary.txt বানাও
2. মডেল: read_file চাই (notes.txt)

## নিজে বানান, পাঁচ ধাপে

পাঁচটা টুকরো মিলেই একটা পুরো Python ফাইল। আলাদা করে কপি করতে হবে না, নিচের বোতামে পুরোটা পাবেন।

### ১. টুল লিখুন

সাধারণ ফাংশন। `safe()` দেখে মডেল যেন `workspace` ফোল্ডারের বাইরে না যায়।

```
WORK = Path("workspace").resolve()          # মডেল শুধু এই ফোল্ডারে কাজ করবে

def safe(path):
    full = (WORK / path).resolve()
    if not full.is_relative_to(WORK):       # ../../ দিয়ে বাইরে যাওয়া বন্ধ
        raise ValueError("এই ফোল্ডারের বাইরে যাওয়া নিষেধ")
    return full

def read_file(path):
    return safe(path).read_text(encoding="utf-8")

def write_file(path, content):
    safe(path).write_text(content, encoding="utf-8")
    return f"{path} লেখা হয়েছে"

FUNCTIONS = {"read_file": read_file, "write_file": write_file}
```

### ২. মডেলকে টুল চেনান

মডেল আপনার কোড দেখে না, শুধু নাম আর বর্ণনা দেখে। তাই বর্ণনা পরিষ্কার লিখুন।

```
SYSTEM = "তুমি একজন সহকারী। ফাইলের কাজ টুল দিয়ে করো। শেষে বাংলায় ছোট উত্তর দাও।"

def tool(name, description, *fields):
    return {"name": name, "description": description, "input_schema": {
        "type": "object",
        "properties": {f: {"type": "string"} for f in fields},
        "required": list(fields)}}

TOOLS = [
    tool("read_file", "একটা ফাইল পড়ে তার লেখা ফেরত দেয়", "path"),
    tool("write_file", "একটা ফাইলে লেখে; আগের লেখা মুছে যায়", "path", "content"),
]
```

### ৩. ব্রেক বসান

লেখার আগে y/n জিজ্ঞেস করে। ভুল হলে প্রোগ্রাম থামে না, ভুলটা মডেলকে জানায়, যাতে সে অন্য পথ ধরে।

```
def run_tool(call):
    result = {"type": "tool_result", "tool_use_id": call.id}
    try:
        if call.name == "write_file":
            answer = input(f"   {call.input['path']} লিখতে দেবেন? (y/n) ")
            if answer.strip().lower() != "y":
                raise PermissionError("ব্যবহারকারী অনুমতি দেননি")
        return {**result, "content": FUNCTIONS[call.name](**call.input)}
    except Exception as error:              # ভুল হলে থামবে না, মডেলকে জানাবে
        return {**result, "content": f"ভুল: {error}", "is_error": True}
```

### ৪. ইঞ্জিন লাগান

`claude()` আসল মডেল ডাকে। `demo()` নকল মডেল: ইন্টারনেট, চাবি বা টাকা ছাড়াই লুপ দেখা যায়।

```
def claude(messages):
    import anthropic
    return anthropic.Anthropic().beta.messages.create(
        model="claude-opus-5-6", max_tokens=16000,
        system=SYSTEM, tools=TOOLS, messages=messages,
        output_config={"effort": "medium"},
        # মডেল কোনো অনুরোধ ফিরিয়ে দিলে অন্য মডেল চেষ্টা করবে
        betas=["server-side-fallback-2026-07-01"], fallbacks="default")

def demo(messages):
    """নকল মডেল: উত্তর আগে থেকে লেখা, শুধু লুপটা দেখার জন্য।"""
    def use(id, name, **data):
        block = Obj(type="tool_use", id=id, name=name, input=data)
        return Obj(stop_reason="tool_use", content=[block])
    if len(messages) == 1:
        return use("t1", "read_file", path="notes.txt")
    if len(messages) == 3:
        return use("t2", "write_file", path="summary.txt",
                   content="শুক্রবার বিকেল ৫টায় মিটিং।\n")
    denied = messages[-1]["content"][0].get("is_error")
    text = "অনুমতি পাইনি, তাই ফাইল লিখিনি।" if denied else "সারাংশ summary.txt-এ রেখেছি।"
    return Obj(stop_reason="end_turn", content=[Obj(type="text", text=text)])
```

### ৫. লুপ ঘোরান

এটাই হৃদয়। টুল চাইলে চালাও, ফল স্মৃতিতে রাখো, আবার ডাকো। টুল না চাইলে থামো।

```
def harness(task, model, max_turns=10):
    messages = [{"role": "user", "content": task}]       # স্মৃতি
    for turn in range(1, max_turns + 1):                 # মিটার
        reply = model(messages)
        messages.append({"role": "assistant", "content": reply.content})
        for block in reply.content:
            if block.type == "text":
                print("মডেল:", block.text)
        if reply.stop_reason != "tool_use":              # আর টুল লাগবে না
            if reply.stop_reason != "end_turn":
                print("থেমে গেছে, কারণ:", reply.stop_reason)
            return messages
        results = []
        for call in reply.content:
            if call.type == "tool_use":
                print(f"{turn}. টুল: {call.name} {call.input}")
                results.append(run_tool(call))
        messages.append({"role": "user", "content": results})
    print("থামলাম: সর্বোচ্চ ধাপ শেষ")
    return messages
```

### এবার চালান

পুরো কোড কপি করে `mini_harness.py` নামে সেভ করুন। তারপর টার্মিনালে:

```
python3 mini_harness.py --demo
```

জিজ্ঞেস করলে একবার `y`, পরের বার `n` দিয়ে দেখুন উত্তর কীভাবে বদলায়।

### আসল মডেল দিয়ে

Claude Console অ্যাকাউন্ট লাগে, আর ব্যবহার অনুযায়ী খরচ হয়। [ant CLI](https://platform.claude.com/docs/en/cli-sdks-libraries/cli/quickstart) দিয়ে লগইন করুন, অথবা `ANTHROPIC_API_KEY` সেট করুন।

```
python3 -m venv .venv
.venv/bin/pip install anthropic
ant auth login
.venv/bin/python mini_harness.py
```

পুরো কোড দেখুন

```
"""মিনি হারনেস: একটা AI মডেলকে ফাইল পড়া ও লেখার ক্ষমতা দেয়।

চাবি ছাড়া চালান:   python3 mini_harness.py --demo
আসল মডেল দিয়ে:    python3 mini_harness.py "notes.txt পড়ে summary.txt বানাও"
"""
import sys
from pathlib import Path
from types import SimpleNamespace as Obj

# === 1 টুল: মডেলের হাত ===
WORK = Path("workspace").resolve()          # মডেল শুধু এই ফোল্ডারে কাজ করবে

def safe(path):
    full = (WORK / path).resolve()
    if not full.is_relative_to(WORK):       # ../../ দিয়ে বাইরে যাওয়া বন্ধ
        raise ValueError("এই ফোল্ডারের বাইরে যাওয়া নিষেধ")
    return full

def read_file(path):
    return safe(path).read_text(encoding="utf-8")

def write_file(path, content):
    safe(path).write_text(content, encoding="utf-8")
    return f"{path} লেখা হয়েছে"

FUNCTIONS = {"read_file": read_file, "write_file": write_file}

# === 2 নির্দেশ ও টুলের তালিকা: মডেল যা জানবে ===
SYSTEM = "তুমি একজন সহকারী। ফাইলের কাজ টুল দিয়ে করো। শেষে বাংলায় ছোট উত্তর দাও।"

def tool(name, description, *fields):
    return {"name": name, "description": description, "input_schema": {
        "type": "object",
        "properties": {f: {"type": "string"} for f in fields},
        "required": list(fields)}}

TOOLS = [
    tool("read_file", "একটা ফাইল পড়ে তার লেখা ফেরত দেয়", "path"),
    tool("write_file", "একটা ফাইলে লেখে; আগের লেখা মুছে যায়", "path", "content"),
]

# === 3 ব্রেক: কাজ করার আগে অনুমতি ===
def run_tool(call):
    result = {"type": "tool_result", "tool_use_id": call.id}
    try:
        if call.name == "write_file":
            answer = input(f"   {call.input['path']} লিখতে দেবেন? (y/n) ")
            if answer.strip().lower() != "y":
                raise PermissionError("ব্যবহারকারী অনুমতি দেননি")
        return {**result, "content": FUNCTIONS[call.name](**call.input)}
    except Exception as error:              # ভুল হলে থামবে না, মডেলকে জানাবে
        return {**result, "content": f"ভুল: {error}", "is_error": True}

# === 4 ইঞ্জিন: মডেলকে ডাকা ===
def claude(messages):
    import anthropic
    return anthropic.Anthropic().beta.messages.create(
        model="claude-opus-5-6", max_tokens=16000,
        system=SYSTEM, tools=TOOLS, messages=messages,
        output_config={"effort": "medium"},
        # মডেল কোনো অনুরোধ ফিরিয়ে দিলে অন্য মডেল চেষ্টা করবে
        betas=["server-side-fallback-2026-07-01"], fallbacks="default")

def demo(messages):
    """নকল মডেল: উত্তর আগে থেকে লেখা, শুধু লুপটা দেখার জন্য।"""
    def use(id, name, **data):
        block = Obj(type="tool_use", id=id, name=name, input=data)
        return Obj(stop_reason="tool_use", content=[block])
    if len(messages) == 1:
        return use("t1", "read_file", path="notes.txt")
    if len(messages) == 3:
        return use("t2", "write_file", path="summary.txt",
                   content="শুক্রবার বিকেল ৫টায় মিটিং।\n")
    denied = messages[-1]["content"][0].get("is_error")
    text = "অনুমতি পাইনি, তাই ফাইল লিখিনি।" if denied else "সারাংশ summary.txt-এ রেখেছি।"
    return Obj(stop_reason="end_turn", content=[Obj(type="text", text=text)])

# === 5 লুপ: হারনেসের হৃদয় ===
def harness(task, model, max_turns=10):
    messages = [{"role": "user", "content": task}]       # স্মৃতি
    for turn in range(1, max_turns + 1):                 # মিটার
        reply = model(messages)
        messages.append({"role": "assistant", "content": reply.content})
        for block in reply.content:
            if block.type == "text":
                print("মডেল:", block.text)
        if reply.stop_reason != "tool_use":              # আর টুল লাগবে না
            if reply.stop_reason != "end_turn":
                print("থেমে গেছে, কারণ:", reply.stop_reason)
            return messages
        results = []
        for call in reply.content:
            if call.type == "tool_use":
                print(f"{turn}. টুল: {call.name} {call.input}")
                results.append(run_tool(call))
        messages.append({"role": "user", "content": results})
    print("থামলাম: সর্বোচ্চ ধাপ শেষ")
    return messages

# === চালু ===
if __name__ == "__main__":
    WORK.mkdir(exist_ok=True)
    notes = WORK / "notes.txt"
    if not notes.exists():
        notes.write_text("মিটিং শুক্রবার বিকেল ৫টায়। রিমা চা আনবে।\n", encoding="utf-8")
    words = [a for a in sys.argv[1:] if a != "--demo"]
    task = " ".join(words) or "notes.txt পড়ে summary.txt বানাও"
    print("কাজ:", task)
    harness(task, demo if "--demo" in sys.argv else claude)
```

অনুশীলন: "ফোল্ডারে কী কী ফাইল আছে" টুল যোগ করুন (উত্তর ভেতরে)

এই কোড ২ নম্বর ধাপের শেষে বসান। লুপে কিছুই বদলাতে হবে না।

```
def list_files():
    return "\n".join(p.name for p in WORK.iterdir())

FUNCTIONS["list_files"] = list_files
TOOLS.append(tool("list_files", "ফোল্ডারে কী কী ফাইল আছে দেখায়"))
```

## সব সময় নিজে লিখতে হয় না

| পথ | লুপ কে দেয় | টুল কে দেয় | কখন নেবেন |
| --- | --- | --- | --- |
| **নিজের লুপ** (এই পাঠ) | আপনি | আপনি | শিখতে, বা প্রতিটা ধাপ নিজের হাতে রাখতে |
| **Tool Runner** (beta) | Anthropic SDK | আপনি | নিজের টুল আছে, লুপ লিখতে চান না |
| **Claude Agent SDK** | তৈরি | তৈরি, সাথে আপনারও | নিজের কম্পিউটারে ফাইল আর কোডের কাজ |
| **Managed Agents** (beta) | Anthropic চালায় | তৈরি, সাথে আপনারও | সার্ভার নিজে সামলাতে না চাইলে |

Claude Code নিজেও একটা হারনেস: ফাইল পড়া, কমান্ড চালানো আর অনুমতি চাওয়া তারই কাজ।

## বুঝেছেন কিনা দেখুন

### মডেল যখন read_file চায়, ফাইলটা আসলে কে পড়ে?

### লুপ কখন থামে?

### টুলে ভুল হলে ভালো হারনেস কী করে?

বাংলা অডিও: চাপ দিয়ে শুনুন