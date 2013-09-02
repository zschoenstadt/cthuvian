SRCDIR	= .
OBJDIR	= .

SOURCES  := $(wildcard $(SRCDIR)/*.py)
OBJECTS  := $(SOURCES:$(SRCDIR)/%.py=$(OBJDIR)/%.pyc)

.PHONEY: clean
clean:
	-rm $(OBJECTS) parser.out lextab.py parsetab.py
	-rm ply/__init__.pyc ply/lex.pyc ply/yacc.pyc

