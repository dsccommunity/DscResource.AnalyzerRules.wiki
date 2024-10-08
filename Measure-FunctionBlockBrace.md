# Measure-FunctionBlockBrace

## SYNOPSIS
Validates the function block braces and new lines around braces.

## SYNTAX

```
Measure-FunctionBlockBrace [-FunctionDefinitionAst] <FunctionDefinitionAst>
 [<CommonParameters>]
```

## DESCRIPTION
Each function should have the opening brace on a separate line.
Also, the opening brace should be followed by a new line.

## EXAMPLES

### EXAMPLE 1
```
Measure-FunctionBlockBrace -FunctionDefinitionAst $ScriptBlockAst
```

## PARAMETERS

### -FunctionDefinitionAst
{{ Fill FunctionDefinitionAst Description }}

```yaml
Type: FunctionDefinitionAst
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### [System.Management.Automation.Language.FunctionDefinitionAst]
## OUTPUTS

### [Microsoft.Windows.Powershell.ScriptAnalyzer.Generic.DiagnosticRecord[]]
## NOTES
None

## RELATED LINKS



