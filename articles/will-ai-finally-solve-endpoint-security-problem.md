(Disclaimer: personal views not associated with NVIDIA)

TL;DR: AI/ML tools today have demonstrated increasing capabilities in discovering and patching endpoint security vulnerabilities automatically, but no, they <u><em>won't</em></u> enable endpoint security solutions to defeat (remote) attackers in the foreseeable future, or even raise the bar meaningfully, until all software components that general-purpose user applications rely on (e.g., administrative system management applications, operating system (OS) kernels, third-party device drivers), collectively known as the software trusted computing base (TCB), are formally verified or at least formally verifiable.

<p align="center">
   <img src="will-ai-finally-solve-endpoint-security-problem-img1.png" alt="Image1" width="600"/>
   <p align="center">  </p>
</p>

Recent news is crowded with reports of AI-enabled cyberattacks against critical infrastructure, banking systems, etc., some of which are carried out through endpoints (e.g., employees' computers/laptops) [1]. Will this situation be temporary, and will endpoint security defenders catch up soon? No.

This is because AI/ML tools benefit attackers more than defenders in today's endpoint security landscape. Why? It is partly due to the asymmetry between attackers and defenders, which I discussed in my previous blogs. Other than that, there are more reasons nowadays:
1. Attackers have <u><em>more powerful</em></u> AI/ML tools than defenders. Defenders cannot protect every endpoint with similarly powerful tools because they have to protect many endpoints <u><em>simultaneously</em></u> in near real time.
2. The limited context length of AI/ML tools makes them better at analyzing small amounts of code than at analyzing a billion lines of code in the software TCB. Thus, these tools do better at discovering vulnerabilities in selected APIs of software components than at doing so across large and complex software components in their entirety.
3. AI/ML tools cannot discover <u><em>all</em></u> security vulnerabilities in the existing software TCB. In other words, there are <u><em>always</em></u> vulnerabilities that can only be detected by more powerful AI tools.

These reasons may still leave defenders with some hope: attackers may find fewer vulnerabilities over time. So we will only see a large pile of security issues now, but not in the near future. <u><em>Unfortunately, this hope will not come true for two reasons</em></u>.

1. Defenders have to analyze and fix accumulated vulnerabilities under tight deadlines. Thus, defenders have to use AI tools with no guarantee of proper fixes and with the possibility of introducing new vulnerabilities or producing unmanageable code.
2. The software TCB keeps growing in size and complexity (e.g., new functionality, performance improvements) with low security assurance (e.g., merging uninspected AI-generated code). AI-assisted coding in the IT industry has been introducing uninspected code containing functional bugs and security vulnerabilities at a tremendous rate [2].

How could the endpoint security industry solve this issue? Defenders have to create new security designs to protect selected security-sensitive applications while minimizing the code size and complexity of the software components they rely on. Defenders could then use AI tools to formally verify the protection.

<p align="center">
   <img src="will-ai-finally-solve-endpoint-security-problem-img2.png" alt="Image1" width="600"/>
   <p align="center">  </p>
</p>

[1] Elizabeth Howcroft, A.J. Vicens, "Binance hackers used fake job interview in $6.3 billion attack". https://www.reuters.com/world/binance-says-hackers-used-fake-job-interview-compromise-computer-before-63-2026-11-03/

[2] Thomas Claburn, "AI-authored code contains worse bugs than software crafted by humans". https://www.theregister.com/software/2025/12/17/ai-authored-code-needs-more-attention-contains-worse-bugs/2576263


