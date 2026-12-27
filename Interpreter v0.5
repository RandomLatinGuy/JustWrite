import random
import string
import re
import sys
import textwrap
import time
from datetime import datetime


class JustWriteInterpreter:
    def __init__(self):
        self.vars = {}
        self.initialized = False

    def is_condition(self, ctrl):
        ctrl = ctrl.strip()
        # Check for comparison/logical operators or boolean literals
        if any(op in ctrl for op in ("=", "!=", "<", ">", " AND ", " OR ", "NOT ")):
            return True
        if ctrl in ("True", "False"):
            return True
        # If it evaluates to an integer, it's a repeat count; otherwise treat as condition
        val = self.eval_expr(ctrl)
        return isinstance(val, bool) or not isinstance(val, int)

    def _split_loop_ctrl(self, line):
        # Find the last ';' that is NOT inside single or double quotes
        in_quote = None
        last_semi = -1
        for idx, ch in enumerate(line):
            if ch in ('"', "'") and (idx == 0 or line[idx - 1] != "\\"):
                if in_quote == ch:
                    in_quote = None
                elif in_quote is None:
                    in_quote = ch
            elif ch == ";" and in_quote is None:
                last_semi = idx
        if last_semi != -1:
            return line[:last_semi], line[last_semi + 1 :]
        return None
        
    def _split_args(self, raw_args):
        args = []
        current = []
        in_quote = None
        for idx, ch in enumerate(raw_args):
            if ch in ('"', "'") and (idx == 0 or raw_args[idx - 1] != "\\"):
                if in_quote == ch:
                    in_quote = None
                elif in_quote is None:
                    in_quote = ch
                current.append(ch)
            elif ch == "," and in_quote is None:
                args.append("".join(current).strip())
                current = []
            else:
                current.append(ch)
        if current or raw_args.strip():
            args.append("".join(current).strip())
        return args


    def eval_expr(self, expr):
        expr = expr.strip()
        # Handle pure string literals
        if (expr.startswith('"') and expr.endswith('"')) or (
            expr.startswith("'") and expr.endswith("'")
        ):
            return expr[1:-1]

        # Replace variable names ONLY outside of string literals
        def replace_vars(match):
            # If the match is a quoted string, leave it untouched
            if match.group(1):
                return match.group(1)
            tok = match.group(2)
            if tok in self.vars:
                return repr(self.vars[tok])
            return tok

        # Expand shorthand chains: Xr = "Yes" OR "yes" -> Xr = "Yes" OR Xr = "yes"
        shorthand_pattern = re.compile(
            r'\b([A-Za-z_]\w*)\s*(=|!=|<|>|<=|>=)\s*("[^"]*"|\'[^\']*\'|-?\d+(?:\.\d+)?|TRUE|FALSE)\s+(OR|AND)\s+(?=("[^"]*"|\'[^\']*\'|-?\d+(?:\.\d+)?|TRUE|FALSE))'
        )

        while True:
            new_expr = shorthand_pattern.sub(r'\1 \2 \3 \4 \1 \2 ', expr)
            if new_expr == expr:
                break
            expr = new_expr

        # Translate '=', 'AND', 'OR', 'NOT', and variables ONLY outside of quotes
        def replace_tokens(match):
            if match.group(1):  # Quoted string: keep untouched
                return match.group(1)
            if match.group(2):  # Standalone '=' -> '=='
                return "=="
            tok = match.group(3)
            if tok == "OR":
                return "or"
            if tok == "AND":
                return "and"
            if tok == "NOT":
                return "not"
            if tok == "TRUE":
                return "True"
            if tok == "FALSE":
                return "False"
            if tok in self.vars:
                return repr(self.vars[tok])
            return tok

        pattern = (
            r'("[^"\\]*(?:\\.[^"\\]*)*"|\'[^\'\\]*(?:\\.[^\'\\]*)*\')'
            r'|((?<![=!<>])=(?!=))'
            r'|\b([A-Za-z_]\w*)\b'
        )
        evaluated = re.sub(pattern, replace_tokens, expr)


        try:
            return eval(evaluated, {"__builtins__": None}, {})
        except Exception:
            return expr

    def exec_statement(self, stmt):
        stmt = stmt.strip()
        if not stmt:
            return

        # X.I -> initialize variable space
        if stmt == "X.I":
            self.vars = {}
            self.initialized = True
            return
        

        # Match Module.Action(Args)
        match = re.match(r"^([A-Z])\.([A-Z])\((.*)\)$", stmt)
        if not match:
            raise SyntaxError(f"Invalid JustWrite syntax: {stmt}")

        mod, act, raw_args = match.groups()

        # C Module (Console)
        if mod == "C":
            if act == "O":
                parts = self._split_args(raw_args)
                print("".join(str(self.eval_expr(p)) for p in parts))
            elif act == "I":
                var_name = raw_args.strip()
                user_val = input()
                # Handle negative numbers as well as positive integers
                if user_val.lstrip("-").isdigit():
                    self.vars[var_name] = int(user_val)
                else:
                    self.vars[var_name] = user_val

        # X Module (Variables)
        elif mod == "X":
            if act == "I":
                parts = [p.strip() for p in raw_args.split(",", 1)]
                var_name = parts[0]
                self.vars[var_name] = (
                    int(self.eval_expr(parts[1])) if len(parts) > 1 else 0
                )
            elif act == "T":
                parts = [p.strip() for p in raw_args.split(",", 1)]
                var_name = parts[0]
                self.vars[var_name] = (
                    str(self.eval_expr(parts[1])) if len(parts) > 1 else ""
                )
            elif act == "S":
                var_name, val_expr = [p.strip() for p in raw_args.split(",", 1)]
                self.vars[var_name] = self.eval_expr(val_expr)
            elif act == "B":
                parts = [p.strip() for p in raw_args.split(",", 1)]
                var_name = parts[0]
                self.vars[var_name] = (
                    bool(self.eval_expr(parts[1])) if len(parts) > 1 else False
                )
        # G Module (Generation)
        elif mod == "G":
            args = self._split_args(raw_args)
            if act == "I":
                var_name = args[0]
                low, high = int(self.eval_expr(args[1])), int(self.eval_expr(args[2]))
                self.vars[var_name] = random.randint(low, high)
            elif act == "B":
                var_name = args[0]
                self.vars[var_name] = random.choice([True, False])
            elif act == "T":
                var_name = args[0]
                length = int(self.eval_expr(args[1]))
                gen_type = str(self.eval_expr(args[2])).upper() if len(args) >= 3 else "AN"
                if gen_type == "AN":
                    chars = string.ascii_letters + string.digits
                    self.vars[var_name] = "".join(random.choice(chars) for _ in range(length))
                else:
                    raise SyntaxError(f"Unknown G.T type: {gen_type}")
            else:
                raise SyntaxError(f"Unknown G action: G.{act}")

        # T Module (Time)
        elif mod == "T":
            args = self._split_args(raw_args)
            if act == "S":
                # T.S(seconds) -> Sleep/pause execution
                seconds = float(self.eval_expr(args[0]))
                time.sleep(seconds)
            elif act == "D":
                # T.D(var) or T.D(var, format) -> Store current date string
                var_name = args[0]
                fmt = str(self.eval_expr(args[1])) if len(args) > 1 else "%Y-%m-%d"
                self.vars[var_name] = datetime.now().strftime(fmt)
            elif act == "T":
                # T.T(var) or T.T(var, format) -> Store current time string
                var_name = args[0]
                fmt = str(self.eval_expr(args[1])) if len(args) > 1 else "%H:%M:%S"
                self.vars[var_name] = datetime.now().strftime(fmt)
            elif act == "E":
                # T.E(var) -> Store current Unix epoch timestamp (integer seconds)
                var_name = args[0]
                self.vars[var_name] = int(time.time())
            else:
                raise SyntaxError(f"Unknown T action: T.{act}")


    def run(self, code):
        lines = [line.rstrip() for line in code.splitlines() if line.strip()]
        self.exec_block(lines)

    def exec_block(self, lines):
        i = 0
        while i < len(lines):
            raw = lines[i]
            line = raw.strip()

            # Logic blocks: L.I(cond), L.L(cond), L.E
            if line.startswith("L.I("):
                branches = []
                while i < len(lines):
                    curr = lines[i].strip()
                    if curr.startswith(("L.I(", "L.L(")) and curr.endswith(")"):
                        cond = curr[4:-1]
                        i += 1
                        sub = []
                        while i < len(lines) and (
                            lines[i].startswith(" ") or lines[i].startswith("\t")
                        ):
                            sub.append(lines[i])
                            i += 1
                        dedented = textwrap.dedent("\n".join(sub)).splitlines()
                        branches.append((cond, dedented))
                    elif curr == "L.E:":
                        i += 1
                        sub = []
                        while i < len(lines) and (
                            lines[i].startswith(" ") or lines[i].startswith("\t")
                        ):
                            sub.append(lines[i])
                            i += 1
                        dedented = textwrap.dedent("\n".join(sub)).splitlines()
                        branches.append(("True", dedented))
                        break
                    else:
                        break

                for cond, sub in branches:
                    if bool(self.eval_expr(cond)):
                        self.exec_block(sub)
                        break
                continue

            # Multi-line loop block starting with ':'
            elif line == ":":
                block = []
                i += 1
                loop_ctrl = "1"
                while i < len(lines):
                    curr = lines[i].strip()
                    split_res = self._split_loop_ctrl(curr)
                    if split_res is not None:
                        stmt_part, ctrl_part = split_res
                        if stmt_part.strip():
                            block.append(stmt_part.strip())
                        loop_ctrl = ctrl_part.strip()
                        break
                    block.append(curr)
                    i += 1

                if self.is_condition(loop_ctrl):
                    while bool(self.eval_expr(loop_ctrl)):
                        self.exec_block(block)
                else:
                    count = int(self.eval_expr(loop_ctrl))
                    for _ in range(count):
                        self.exec_block(block)

            # Single-line loop (e.g., C.O("Hi!");3 or C.I(Xr);Xr!="quit")
            else:
                split_res = self._split_loop_ctrl(line)
                if split_res is not None:
                    stmt_part, ctrl_part = split_res
                    ctrl = ctrl_part.strip()
                    if self.is_condition(ctrl):
                        while bool(self.eval_expr(ctrl)):
                            self.exec_statement(stmt_part)
                    else:
                        count = int(self.eval_expr(ctrl))
                        for _ in range(count):
                            self.exec_statement(stmt_part)
                else:
                    self.exec_statement(line)

            i += 1


if __name__ == "__main__":
    filename = sys.argv[1] if len(sys.argv) > 1 else "Game.jwp"

    with open(filename, "r", encoding="utf-8") as f:
        source = f.read()

    interpreter = JustWriteInterpreter()
    interpreter.run(source)
# Simple, so you can JustWrite. JustWrite v0.5