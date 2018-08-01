# sqlacodegen

pip install sqlacodegen

(https://pypi.python.org/pypi/sqlacodegen)


# 미디엄 텍스트등을 사용하면 에러날때

https://github.com/agronholm/sqlacodegen/issues/65

THIS is not the proper fix, but it worked for me and so far no further issues:
in .\dialects\mysql\base.py
modify:

def visit_VARCHAR(self, type_, **kw):
        if type_.length:
            return self._extend_string(
                type_, {}, "VARCHAR(%d)" % type_.length)
        else:
            raise exc.CompileError(
                "VARCHAR requires a length on dialect %s" %
                self.dialect.name)
to:

def visit_VARCHAR(self, type_, **kw):
        if type_.length is None:
            type_.length = 255
        if type_.length:
            return self._extend_string(
                type_, {}, "VARCHAR(%d)" % type_.length)
        else:
            raise exc.CompileError(
                "VARCHAR requires a length on dialect %s" %
                self.dialect.name)