---
name: react-tauri-query
description: Boas práticas de integração entre React, React Query, Zod e a API IPC do Tauri v2.
---

# React + Tauri + React Query - Integration Guidelines

Esta skill define as melhores práticas para a integração entre o frontend React e o backend Tauri v2, otimizando o fluxo de dados, tipagem, validação de formulários e renderização de estado assíncrono.

## 1. Comunicação Segura com Tauri IPC (`invoke`)

Sempre encapsule as chamadas do Tauri `invoke` em funções utilitárias ou serviços com tipagem TypeScript estrita, para isolar a infraestrutura de chamada do Tauri do restante dos componentes React.

```typescript
// src/services/studentService.ts
import { invoke } from '@tauri-apps/api/core';
import { Student, StudentInput } from '../types';

export const studentService = {
  getById: async (id: number): Promise<Student> => {
    return invoke<Student>('get_student_by_id', { id });
  },
  
  create: async (student: StudentInput): Promise<Student> => {
    return invoke<Student>('create_student', { student });
  }
};
```

## 2. Gerenciamento de Estado Assíncrono com React Query

Evite usar `useEffect` para carregar dados do Tauri backend. Use `useQuery` e `useMutation` do **React Query** para gerenciar cache, revalidação automática, estados de carregamento (`isLoading`) e de erro (`isError`).

```typescript
// src/hooks/useStudents.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { studentService } from '../services/studentService';
import { StudentInput } from '../types';

export const useStudent = (id: number) => {
  return useQuery({
    queryKey: ['students', id],
    queryFn: () => studentService.getById(id),
    enabled: !!id,
  });
};

export const useCreateStudent = () => {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (newStudent: StudentInput) => studentService.create(newStudent),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['students'] });
    },
  });
};
```

## 3. Validação de Formulários com Zod e React Hook Form

Utilize o Zod para validação rigorosa de esquemas de dados no cliente antes de enviá-los via Tauri Commands para o backend em Rust.

```typescript
// src/schemas/studentSchema.ts
import * as z from 'zod';

export const studentInputSchema = z.object({
  name: z.string().min(3, 'O nome deve ter no mínimo 3 caracteres'),
  cpf: z.string().length(11, 'CPF deve conter 11 dígitos numéricos'),
  email: z.string().email('E-mail inválido'),
  status: z.enum(['Active', 'Inactive', 'Suspended']),
});

export type StudentFormData = z.infer<typeof studentInputSchema>;
```

### Componentização no React:
```typescript
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { studentInputSchema, StudentFormData } from './schemas/studentSchema';

export const StudentForm = () => {
  const { register, handleSubmit, formState: { errors } } = useForm<StudentFormData>({
    resolver: zodResolver(studentInputSchema),
  });

  const createStudentMutation = useCreateStudent();

  const onSubmit = (data: StudentFormData) => {
    createStudentMutation.mutate(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      <div>
        <label className="text-sm font-medium">Nome do Aluno</label>
        <input {...register('name')} className="input-field" />
        {errors.name && <span className="text-red-500 text-xs">{errors.name.message}</span>}
      </div>
      <button type="submit" disabled={createStudentMutation.isPending}>
        {createStudentMutation.isPending ? 'Salvando...' : 'Salvar Aluno'}
      </button>
    </form>
  );
};
```

## 4. UI/UX Premium e Micro-interações
- Use transições CSS suaves para botões em estados de carregamento ou submissão (`transition-all duration-300`).
- Adicione esqueletos de carregamento (Skeletons) em vez de telas em branco durante a execução de Tauri Commands lentos.
