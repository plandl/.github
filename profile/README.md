# PlanDL

**An LLM-first language for floor plans.** An AI assistant writes a home as JSON, a checker says what is wrong with it and how to fix it, and the same file becomes a drawing, or a 3D model you can walk through.

<table>
  <tr>
    <td width="50%"><a href="https://plandl.org/examples/three-bedroom-house/"><img src="https://plandl.org/readme/three-bedroom-house-2d.svg" width="100%" alt="Floor plan drawing of a three-bedroom house in a fenced garden, with its furniture, terrace, flower beds and trees. Each room is labelled with its name and area."></a></td>
    <td width="50%"><a href="https://plandl.org/docs/3d-view/"><img src="https://plandl.org/readme/three-bedroom-house-3d.jpg" width="100%" alt="The same house as a 3D model with the roofs off, seen from above at an angle in low evening sun."></a></td>
  </tr>
</table>

<sub>One plan, drawn in 2D and in 3D: the <a href="https://plandl.org/examples/three-bedroom-house/">three-bedroom house</a> example.</sub>

## Start here

- **Draw a home:** [plandl.com](https://plandl.com/) is the free editor.
- **Learn the language:** [plandl.org](https://plandl.org/) has the documentation, the examples and a playground.
- **Give it to your coding agent:** `npx skills add plandl/plandl`
- **Connect Claude, ChatGPT or another assistant:** the MCP server is `https://plandl.com/mcp`.

PlanDL 1.0 is out since 31 December 2026: a plan that works in it [keeps working](https://plandl.org/docs/compatibility/) in every 1.x version.

## Repositories

| Repository | What it is |
|---|---|
| [plandl](https://github.com/plandl/plandl) | The language: its specification, the checker, the `plandl` command and the agent skill |
| [plandl-render](https://github.com/plandl/plandl-render) | The drawing: SVG and PNG, the 3D model, and a viewer for any web page |
| [skyplandl](https://github.com/plandl/skyplandl) | SkyPlanDL, a desktop app: talk, and the plan is built as you speak |
| [plandl-bench](https://github.com/plandl/plandl-bench) | A benchmark: how well vision models read a floor plan and write it in PlanDL |
| [plandl-model](https://github.com/plandl/plandl-model) | Data, training and evaluation for a model that writes PlanDL |

All of them are open source under the MIT License.

Found a mistake, or missing something in the language? [Open an issue](https://github.com/plandl/plandl/issues). For anything else, write to [contact@plandl.com](mailto:contact@plandl.com).
