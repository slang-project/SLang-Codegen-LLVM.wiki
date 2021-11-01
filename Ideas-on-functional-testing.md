# Test driver

## Draft

```python
import os
import pathlib
import subprocess
import uuid


class CodegenTestingError(Exception):
    """Base class for exceptions in the codegen testing framework."""


class ExecutableGenerationError(CodegenTestingError):
    """Exception raised when executable generation failed."""

    def __init__(self, completed_process: subprocess.CompletedProcess):
        super().__init__(f'Executable generation failed: {completed_process}')


class Path:
    def __init__(self, path_like: os.PathLike):
        self._real_path = Path.pure_to_real(path_like)

    def __getattr__(self, name):
        return getattr(self._real_path, name)

    @staticmethod
    def pure_to_real(pure_path: os.PathLike, strict: bool = False):
        concrete_path = pathlib.Path(pure_path)
        try:
            concrete_path = concrete_path.expanduser()
        except RuntimeError:
            if strict:
                raise
        concrete_path = concrete_path.resolve(strict)
        concrete_path = pathlib.PurePath(concrete_path)
        return concrete_path

    def __str__(self) -> str:
        return str(self._real_path)


class SystemCommand:
    def __init__(self, args, autorun=True):
        self._args = [arg if isinstance(arg, (str, bytes, os.PathLike)) else str(arg) for arg in args]
        self._last_completed = None
        if autorun:
            self.run()

    def _get_last_completed_process(self):
        return self._last_completed

    def run(self) -> subprocess.CompletedProcess:
        self._last_completed = subprocess.run(self._args)
        return self

    def was_run(self) -> bool:
        return self._last_completed is not None

    def last_run_succeeded(self) -> bool:
        return self.was_run() and self._get_last_completed_process().returncode == 0

    def last_run_failed(self) -> bool:
        return self.was_run() and self._get_last_completed_process().returncode != 0


class ExecutableGenerator:
    def __init__(self, generator_path: Path, cleanup=True):
        self._generator_path = generator_path
        if not isinstance(self._generator_path, Path):
            raise TypeError('Class `ExecutableGenerator` expects `generator_path` of type `Path` for `__init__()`')
        self._out_paths = set() if cleanup else None
        self._random_file_name = self._get_next_random_file_name()

    def __enter__(self):
        return self

    def __exit__(self, type, value, traceback):
        self.delete_output_files()

    def generate(self, out_path: Path | None = None):
        if out_path is None:
            out_path = next(self._random_file_name)
        elif not isinstance(out_path, Path):
            raise TypeError('Class `ExecutableGenerator` expects `out_path` of type `Path` for `generate()`')

        cmd_args = [
            self._generator_path,
            out_path,
            'args_count.cpp',  # TODO
        ]
        result = SystemCommand(cmd_args)
        if result.last_run_failed():
            raise ExecutableGenerationError(result._get_last_completed_process())

        if self._out_paths is not None:
            self._out_paths.add(out_path)
        return out_path

    def delete_output_files(self):
        if self._out_paths is not None:
            for path in self._out_paths:
                os.remove(path)

    def _get_next_random_file_name(self):
        while True:
            yield Path(str(uuid.uuid4())).with_suffix('.out')


if __name__ == '__main__':
    generator_src_path = Path('pseudo_compiler.cpp')
    generator_path = Path('pseudo_compiler')
    assert SystemCommand(['clang++-8', '-o', generator_path, generator_src_path]).last_run_succeeded()  # TODO

    with ExecutableGenerator(generator_path) as executable_gen:
        out_file_path = executable_gen.generate()
        assert SystemCommand([out_file_path]).last_run_succeeded()
```